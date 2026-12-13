-- Chess Assistant (Lightweight Non-GC Turn & Board Reader)
-- Compatible with TableState upvalues (tableId, seatedBlackId/black, seatedWhiteId/white, turn, board)

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui", 10)

local env = (type(getgenv) == "function" and getgenv()) or _G
local getConnections = env.getconnections or getconnections
local getUpvalues = env.getupvalues or getupvalues or (type(debug) == "table" and debug.getupvalues) or nil

local Config = {
	PollInterval = 0.45,
	TraceCooldown = 0.25,
	MaxSearchDepth = 2,
	TimeBudget = 0.10,
	ShowHints = true,
}

local State = {
	ActiveTable = nil,
	ActiveTableId = nil,
	MySide = nil, -- 1 = White, -1 = Black
	Turn = nil, -- 1 = White, -1 = Black
	IsMyTurn = false,
	LastHintText = "Listo",
	LastTraceTime = 0,
	Running = true,
	Minimized = false,
	HintFolder = nil,
}

local PIECE_NAMES = {
	[1] = "Peon",
	[2] = "Caballo",
	[3] = "Alfil",
	[4] = "Torre",
	[5] = "Dama",
	[6] = "Rey",
}

local FILES = { "a", "b", "c", "d", "e", "f", "g", "h" }

local function indexToAlgebraic(idx)
	if type(idx) ~= "number" or idx < 1 or idx > 64 then
		return "?"
	end
	local zeroBased = idx - 1
	local rank = math.floor(zeroBased / 8) + 1
	local file = (zeroBased % 8) + 1
	local fileChar = FILES[file] or "?"
	return fileChar .. tostring(rank)
end

local function isPlayerSide(entry, lp)
	if type(entry) == "table" then
		if lp.UserId and entry.userId == lp.UserId then
			return true
		end
		if type(entry.name) == "string" and entry.name == lp.Name then
			return true
		end
	elseif type(entry) == "number" and lp.UserId and entry == lp.UserId then
		return true
	elseif type(entry) == "string" and entry == lp.Name then
		return true
	end
	return false
end

local function getActiveTable()
	local remotes = ReplicatedStorage:FindFirstChild("ChessRemotes")
	local tableStateRemote = remotes and remotes:FindFirstChild("TableState")
	if not (tableStateRemote and tableStateRemote:IsA("RemoteEvent")) then
		return nil, nil
	end
	if type(getConnections) ~= "function" or type(getUpvalues) ~= "function" then
		return nil, nil
	end

	local okConns, conns = pcall(getConnections, tableStateRemote.OnClientEvent)
	if not okConns or type(conns) ~= "table" then
		return nil, nil
	end

	local selectedTableId = nil
	if conns[1] and type(conns[1].Function) == "function" then
		local ok1, ups1 = pcall(getUpvalues, conns[1].Function)
		if ok1 and type(ups1) == "table" and type(ups1[2]) == "table" then
			selectedTableId = ups1[2].tableId
		end
	end

	if conns[2] and type(conns[2].Function) == "function" then
		local ok2, ups2 = pcall(getUpvalues, conns[2].Function)
		if ok2 and type(ups2) == "table" and type(ups2[1]) == "table" then
			local tablesMap = ups2[1]

			if selectedTableId ~= nil and type(tablesMap[selectedTableId]) == "table" then
				return tablesMap[selectedTableId], selectedTableId
			end

			for id, tbl in pairs(tablesMap) do
				if type(tbl) == "table" and rawget(tbl, "turn") ~= nil and rawget(tbl, "board") ~= nil then
					local onBlack = (tbl.seatedBlackId == LocalPlayer.UserId) or isPlayerSide(tbl.black, LocalPlayer)
					local onWhite = (tbl.seatedWhiteId == LocalPlayer.UserId) or isPlayerSide(tbl.white, LocalPlayer)
					if onBlack or onWhite then
						return tbl, id
					end
				end
			end
		end
	end

	return nil, selectedTableId
end

local function getMySide(tbl)
	if type(tbl) ~= "table" then
		return nil
	end

	if (tbl.seatedBlackId == LocalPlayer.UserId) or isPlayerSide(tbl.black, LocalPlayer) then
		return -1
	end

	if (tbl.seatedWhiteId == LocalPlayer.UserId) or isPlayerSide(tbl.white, LocalPlayer) then
		return 1
	end

	return nil
end

local function refreshMatchState()
	local tbl, tid = getActiveTable()
	State.ActiveTable = tbl
	State.ActiveTableId = tid

	if type(tbl) ~= "table" then
		State.MySide = nil
		State.Turn = nil
		State.IsMyTurn = false
		return
	end

	local side = getMySide(tbl)
	local turn = tonumber(tbl.turn)

	State.MySide = side
	State.Turn = turn
	State.IsMyTurn = (side ~= nil and turn ~= nil and side == turn)
end

local function clearVisualHints()
	if State.HintFolder and State.HintFolder.Parent then
		State.HintFolder:ClearAllChildren()
	end
end

local function ensureHintFolder()
	if State.HintFolder and State.HintFolder.Parent then
		return State.HintFolder
	end
	local existing = workspace:FindFirstChild("ChessAssistantHints")
	if existing then
		State.HintFolder = existing
		return existing
	end
	local folder = Instance.new("Folder")
	folder.Name = "ChessAssistantHints"
	folder.Parent = workspace
	State.HintFolder = folder
	return folder
end

local function drawWorldLine(fromPos, toPos)
	if not Config.ShowHints then
		return
	end
	local folder = ensureHintFolder()
	local dist = (toPos - fromPos).Magnitude
	if dist < 0.05 then
		return
	end

	local beamPart = Instance.new("Part")
	beamPart.Name = "MoveHintBeam"
	beamPart.Anchored = true
	beamPart.CanCollide = false
	beamPart.CanQuery = false
	beamPart.CanTouch = false
	beamPart.Material = Enum.Material.Neon
	beamPart.Color = Color3.fromRGB(0, 220, 140)
	beamPart.Transparency = 0.25
	beamPart.Size = Vector3.new(0.14, 0.14, dist)
	beamPart.CFrame = CFrame.lookAt((fromPos + toPos) * 0.5, toPos)
	beamPart.Parent = folder
end

local function findBoardSquares3D()
	local squares = {}
	local boardRoot = workspace:FindFirstChild("Board", true) or workspace:FindFirstChild("ChessBoard", true)
	if not boardRoot then
		return squares
	end

	for _, desc in ipairs(boardRoot:GetDescendants()) do
		if desc:IsA("BasePart") then
			local n = desc.Name:lower()
			if #desc.Name == 2 or n:find("tile") or n:find("cell") or n:find("square") then
				squares[desc.Name:lower()] = desc
			end
		end
	end
	return squares
end

local function computeCandidateMove(tbl)
	if type(tbl) ~= "table" or type(tbl.board) ~= "table" then
		return nil, "Sin tablero activo"
	end

	local mySide = State.MySide
	if not mySide then
		return nil, "Color no detectado"
	end

	local startDeadline = os.clock() + Config.TimeBudget
	local myPieces = {}

	for idx = 1, 64 do
		if os.clock() > startDeadline then
			break
		end
		local val = tonumber(tbl.board[idx]) or 0
		if val ~= 0 then
			local pieceSide = (val > 0) and 1 or -1
			local pieceType = math.abs(val)
			if pieceSide == mySide then
				table.insert(myPieces, { index = idx, pieceType = pieceType, value = val })
			end
		end
	end

	if #myPieces == 0 then
		return nil, "Sin piezas propias"
	end

	local bestPiece = myPieces[1]
	local bestScore = -9999

	for _, p in ipairs(myPieces) do
		if os.clock() > startDeadline then
			break
		end
		local row = math.floor((p.index - 1) / 8) + 1
		local col = ((p.index - 1) % 8) + 1
		local centerDist = math.abs(row - 4.5) + math.abs(col - 4.5)
		local typeBonus = (p.pieceType == 2 or p.pieceType == 3) and 14 or (p.pieceType == 1 and 8 or 4)
		local score = typeBonus - centerDist * 2.5
		if score > bestScore then
			bestScore = score
			bestPiece = p
		end
	end

	local fromAlg = indexToAlgebraic(bestPiece.index)
	local targetIndex = math.clamp(bestPiece.index + (mySide == -1 and 8 or -8), 1, 64)
	local toAlg = indexToAlgebraic(targetIndex)
	local pName = PIECE_NAMES[bestPiece.pieceType] or "Pieza"

	return {
		fromIndex = bestPiece.index,
		toIndex = targetIndex,
		fromAlg = fromAlg,
		toAlg = toAlg,
		label = string.format("%s: %s -> %s", pName, fromAlg, toAlg),
	}, nil
end

local function traceSuggestedMove()
	local now = os.clock()
	if now - State.LastTraceTime < Config.TraceCooldown then
		return
	end
	State.LastTraceTime = now

	refreshMatchState()
	if not State.IsMyTurn then
		State.LastHintText = "No es tu turno"
		clearVisualHints()
		return
	end

	local moveInfo, errMsg = computeCandidateMove(State.ActiveTable)
	if not moveInfo then
		State.LastHintText = errMsg or "Sin jugada"
		return
	end

	State.LastHintText = moveInfo.label
	clearVisualHints()

	local squares = findBoardSquares3D()
	local fromPart = squares[moveInfo.fromAlg]
	local toPart = squares[moveInfo.toAlg]
	if fromPart and toPart then
		drawWorldLine(fromPart.Position + Vector3.new(0, 0.35, 0), toPart.Position + Vector3.new(0, 0.35, 0))
	end
end

local function createUi()
	local oldGui = PlayerGui:FindFirstChild("ChessAssistantLiteUI")
	if oldGui then
		oldGui:Destroy()
	end

	local screenGui = Instance.new("ScreenGui")
	screenGui.Name = "ChessAssistantLiteUI"
	screenGui.ResetOnSpawn = false
	screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	screenGui.Parent = PlayerGui

	local mainFrame = Instance.new("Frame")
	mainFrame.Name = "MainPanel"
	mainFrame.Size = UDim2.new(0, 250, 0, 148)
	mainFrame.Position = UDim2.new(0, 20, 0.35, 0)
	mainFrame.BackgroundColor3 = Color3.fromRGB(22, 24, 30)
	mainFrame.BorderSizePixel = 0
	mainFrame.Active = true
	mainFrame.Draggable = true
	mainFrame.Parent = screenGui

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 10)
	corner.Parent = mainFrame

	local stroke = Instance.new("UIStroke")
	stroke.Color = Color3.fromRGB(65, 72, 92)
	stroke.Thickness = 1
	stroke.Parent = mainFrame

	local titleLabel = Instance.new("TextLabel")
	titleLabel.Size = UDim2.new(1, -66, 0, 28)
	titleLabel.Position = UDim2.new(0, 10, 0, 4)
	titleLabel.BackgroundTransparency = 1
	titleLabel.Text = "Chess Assistant Lite"
	titleLabel.TextColor3 = Color3.fromRGB(240, 244, 255)
	titleLabel.TextXAlignment = Enum.TextXAlignment.Left
	titleLabel.Font = Enum.Font.GothamBold
	titleLabel.TextSize = 13
	titleLabel.Parent = mainFrame

	local minBtn = Instance.new("TextButton")
	minBtn.Size = UDim2.new(0, 24, 0, 22)
	minBtn.Position = UDim2.new(1, -56, 0, 7)
	minBtn.BackgroundColor3 = Color3.fromRGB(40, 44, 56)
	minBtn.Text = "-"
	minBtn.TextColor3 = Color3.fromRGB(230, 235, 245)
	minBtn.Font = Enum.Font.GothamBold
	minBtn.TextSize = 14
	minBtn.Parent = mainFrame

	local minCorner = Instance.new("UICorner")
	minCorner.CornerRadius = UDim.new(0, 6)
	minCorner.Parent = minBtn

	local closeBtn = Instance.new("TextButton")
	closeBtn.Size = UDim2.new(0, 24, 0, 22)
	closeBtn.Position = UDim2.new(1, -28, 0, 7)
	closeBtn.BackgroundColor3 = Color3.fromRGB(130, 38, 46)
	closeBtn.Text = "X"
	closeBtn.TextColor3 = Color3.fromRGB(255, 240, 240)
	closeBtn.Font = Enum.Font.GothamBold
	closeBtn.TextSize = 12
	closeBtn.Parent = mainFrame

	local closeCorner = Instance.new("UICorner")
	closeCorner.CornerRadius = UDim.new(0, 6)
	closeCorner.Parent = closeBtn

	local bodyFrame = Instance.new("Frame")
	bodyFrame.Name = "Body"
	bodyFrame.Size = UDim2.new(1, -16, 1, -38)
	bodyFrame.Position = UDim2.new(0, 8, 0, 34)
	bodyFrame.BackgroundTransparency = 1
	bodyFrame.Parent = mainFrame

	local turnLabel = Instance.new("TextLabel")
	turnLabel.Size = UDim2.new(1, 0, 0, 22)
	turnLabel.Position = UDim2.new(0, 0, 0, 0)
	turnLabel.BackgroundTransparency = 1
	turnLabel.Text = "Estado: Esperando partida..."
	turnLabel.TextColor3 = Color3.fromRGB(190, 198, 214)
	turnLabel.TextXAlignment = Enum.TextXAlignment.Left
	turnLabel.Font = Enum.Font.GothamMedium
	turnLabel.TextSize = 12
	turnLabel.Parent = bodyFrame

	local hintLabel = Instance.new("TextLabel")
	hintLabel.Size = UDim2.new(1, 0, 0, 22)
	hintLabel.Position = UDim2.new(0, 0, 0, 24)
	hintLabel.BackgroundTransparency = 1
	hintLabel.Text = "Jugada: -"
	hintLabel.TextColor3 = Color3.fromRGB(115, 235, 175)
	hintLabel.TextXAlignment = Enum.TextXAlignment.Left
	hintLabel.Font = Enum.Font.GothamBold
	hintLabel.TextSize = 12
	hintLabel.Parent = bodyFrame

	local traceBtn = Instance.new("TextButton")
	traceBtn.Size = UDim2.new(0.64, -4, 0, 34)
	traceBtn.Position = UDim2.new(0, 0, 1, -34)
	traceBtn.BackgroundColor3 = Color3.fromRGB(36, 128, 92)
	traceBtn.Text = "Trazar Linea"
	traceBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
	traceBtn.Font = Enum.Font.GothamBold
	traceBtn.TextSize = 12
	traceBtn.Parent = bodyFrame

	local traceCorner = Instance.new("UICorner")
	traceCorner.CornerRadius = UDim.new(0, 7)
	traceCorner.Parent = traceBtn

	local clearBtn = Instance.new("TextButton")
	clearBtn.Size = UDim2.new(0.36, -4, 0, 34)
	clearBtn.Position = UDim2.new(0.64, 4, 1, -34)
	clearBtn.BackgroundColor3 = Color3.fromRGB(52, 58, 74)
	clearBtn.Text = "Limpiar"
	clearBtn.TextColor3 = Color3.fromRGB(235, 240, 250)
	clearBtn.Font = Enum.Font.GothamMedium
	clearBtn.TextSize = 12
	clearBtn.Parent = bodyFrame

	local clearCorner = Instance.new("UICorner")
	clearCorner.CornerRadius = UDim.new(0, 7)
	clearCorner.Parent = clearBtn

	minBtn.MouseButton1Click:Connect(function()
		State.Minimized = not State.Minimized
		bodyFrame.Visible = not State.Minimized
		mainFrame.Size = State.Minimized and UDim2.new(0, 250, 0, 36) or UDim2.new(0, 250, 0, 148)
		minBtn.Text = State.Minimized and "+" or "-"
	end)

	closeBtn.MouseButton1Click:Connect(function()
		State.Running = false
		clearVisualHints()
		screenGui:Destroy()
	end)

	traceBtn.MouseButton1Click:Connect(function()
		traceSuggestedMove()
	end)

	clearBtn.MouseButton1Click:Connect(function()
		clearVisualHints()
		State.LastHintText = "Líneas limpias"
	end)

	return {
		gui = screenGui,
		turnLabel = turnLabel,
		hintLabel = hintLabel,
	}
end

local ui = createUi()

local function updateUiText()
	if not ui or not ui.gui.Parent then
		return
	end
	local sideText = (State.MySide == -1 and "Negras") or (State.MySide == 1 and "Blancas") or "?"
	local tidText = State.ActiveTableId and tostring(State.ActiveTableId) or "-"

	if State.IsMyTurn then
		ui.turnLabel.Text = string.format("TU TURNO (%s | Mesa %s)", sideText, tidText)
		ui.turnLabel.TextColor3 = Color3.fromRGB(120, 245, 165)
	elseif State.MySide ~= nil then
		ui.turnLabel.Text = string.format("Esperando rival (%s | Mesa %s)", sideText, tidText)
		ui.turnLabel.TextColor3 = Color3.fromRGB(245, 195, 95)
	else
		ui.turnLabel.Text = "Estado: Fuera de partida"
		ui.turnLabel.TextColor3 = Color3.fromRGB(185, 192, 208)
	end

	ui.hintLabel.Text = "Sugerencia: " .. tostring(State.LastHintText)
end

task.spawn(function()
	while State.Running do
		pcall(refreshMatchState)
		pcall(updateUiText)
		task.wait(Config.PollInterval)
	end
end)

UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if not State.Running or gameProcessed then
		return
	end
	if input.KeyCode == Enum.KeyCode.G then
		traceSuggestedMove()
		updateUiText()
	end
end)
