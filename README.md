
-- ADMIN PANEL (menu circular) - só a interface
-- Botões da página principal ligam/desligam e chamam Actions[nome](on).
-- MAP abre a lista de mapas e SHERIFF abre a lista de jogadores do servidor
-- (paginação < 1/2 >).

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local Stats = game:GetService("Stats")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TextChatService = game:GetService("TextChatService")

local parent = (gethui and gethui()) or game:GetService("CoreGui")
pcall(function()
	if parent:FindFirstChild("AdminPanelRadial") then
		parent.AdminPanelRadial:Destroy()
	end
end)

local NAMES = {
	"ESP", "MAP", "SHERIFF", "MURDERER", "SISTEMA",
	"KUROMI", "VANHUB", "SNOWY COIL", "GRAVITY COIL", "SPEED COIL",
	"RAINBOW COIL", "CARPET", "CAT", "COOL", "SKINS MMV",
}

local MAPS = {
	"RESEARCH FACILITY", "HOSPITAL 3", "HOTEL 2", "BANK 2", "FACTORY", "POLICE STATION",
	"MANSION 2", "HOUSE 2", "OFFICE 3", "MIL BASE", "BIO LAB", "WORKPLACE",
	"PIER", "SKI VILLAGE", "SPACESHIP", "YACHT", "CHRISTMAS IN ITALY", "VAMPIRE'S CASTLE",
	"BEACH RESORT", "SKI LODGE", "ICE CASTLE", "BARN (INFECTION)", "MINESHAFT 2", "TRAIN STATION",
	"FARMHOUSE", "MANOR", "LOG CABIN", "WORKSHOP", "HAUNTED HOUSE 2",
}
local PER_PAGE = 12

local Actions = {}
for _, n in ipairs(NAMES) do
	Actions[n] = function(on)
		print(n, on and "ON" or "OFF")
	end
end

local KUROMI_URL = "https://pastefy.app/cXczkImO/raw"
Actions["KUROMI"] = function(on)
	local pg = Players.LocalPlayer:WaitForChild("PlayerGui")
	local g = pg:FindFirstChild("KuromiHubGUI")
	if on then
		if g then
			g.Enabled = true
			return
		end
		local ok, err = pcall(function()
			loadstring(game:HttpGet(KUROMI_URL))()
		end)
		if not ok then
			warn("[ADMIN PANEL] erro ao carregar KUROMI: " .. tostring(err))
		end
	elseif g then
		g.Enabled = false
	end
end

local VANHUB_URL = "https://tinyurl.com/BombGoldLoader"
local vanhubLoaded = false
Actions["VANHUB"] = function(on)
	if on and not vanhubLoaded then
		vanhubLoaded = true
		local ok, err = pcall(function()
			loadstring(game:HttpGet(VANHUB_URL))()
		end)
		if not ok then
			vanhubLoaded = false
			warn("[ADMIN PANEL] erro ao carregar VANHUB: " .. tostring(err))
		end
	end
end

-- COILS
local COIL_SOUND_ID = 16619553
local SPEED_COIL_SOUND_ID = 99173388
local SPEED_COIL_GEAR_ID = 99119158
local SPEED_COIL_SPEED = 50
local RAINBOW_COIL_ID = 16688968

local Debris = game:GetService("Debris")
local SoundService = game:GetService("SoundService")

local function playSound(soundId)
	local snd = Instance.new("Sound")
	snd.SoundId = "rbxassetid://" .. soundId
	snd.Volume = 1
	snd.Parent = SoundService
	snd:Play()
	Debris:AddItem(snd, 10)
end

local function playCoilSound()
	playSound(COIL_SOUND_ID)
end

local baseGravity = workspace.Gravity
local activeCoil = nil
local activePct = 1
local gravityConn = nil

local function applyGravity(label, pct)
	activeCoil = label
	activePct = pct
	if not gravityConn then
		gravityConn = RunService.Heartbeat:Connect(function()
			workspace.Gravity = baseGravity * activePct
		end)
	end
end

local function restoreGravity(label)
	if activeCoil ~= label then return end
	activeCoil = nil
	if gravityConn then
		gravityConn:Disconnect()
		gravityConn = nil
	end
	workspace.Gravity = baseGravity
end

local function makeCoilAction(label, assetId, gravityPct)
	local on_ = false
	local tool_ = nil

	local function give()
		if tool_ and tool_.Parent then return end
		local lp = Players.LocalPlayer
		local backpack = lp:WaitForChild("Backpack")

		local ok, obj = pcall(function()
			return game:GetObjects("rbxassetid://" .. assetId)[1]
		end)

		if not ok or not obj then
			warn("[ADMIN PANEL] erro ao carregar " .. label .. ": " .. tostring(obj))
			return
		end

		local tool = obj:IsA("Tool") and obj or obj:FindFirstChildWhichIsA("Tool", true)
		if not tool then
			warn("[ADMIN PANEL] " .. label .. ": ferramenta não encontrada")
			obj:Destroy()
			return
		end

		tool.Equipped:Connect(function()
			playCoilSound()
			applyGravity(label, gravityPct)
		end)

		tool.Unequipped:Connect(function()
			restoreGravity(label)
		end)

		tool.Parent = backpack
		tool_ = tool
	end

	Players.LocalPlayer.CharacterAdded:Connect(function()
		restoreGravity(label)
		if on_ then
			task.wait(1)
			give()
		end
	end)

	return function(on)
		on_ = on
		if on then
			give()
		elseif tool_ then
			restoreGravity(label)
			tool_:Destroy()
			tool_ = nil
		end
	end
end

-- SPEED COIL
local function makeSpeedCoilAction(assetId, walkSpeed)
	local on_ = false
	local tool_ = nil
	local loadingTool = false
	local speedConn = nil
	local baseSpeed = 16

	local function humanoid()
		local char = Players.LocalPlayer.Character
		return char and char:FindFirstChildOfClass("Humanoid")
	end

	local function captureBaseSpeed()
		local hum = humanoid()
		if hum and not speedConn then
			baseSpeed = hum.WalkSpeed
		end
	end

	local function applySpeed()
		if speedConn then return end
		captureBaseSpeed()
		speedConn = RunService.Heartbeat:Connect(function()
			local hum = humanoid()
			if hum then
				hum.WalkSpeed = walkSpeed
			end
		end)
	end

	local function restoreSpeed()
		if speedConn then
			speedConn:Disconnect()
			speedConn = nil
		end
		local hum = humanoid()
		if hum then
			hum.WalkSpeed = baseSpeed
		end
	end

	local function give()
		if loadingTool or (tool_ and tool_.Parent) then return end
		loadingTool = true

		local lp = Players.LocalPlayer
		local backpack = lp:WaitForChild("Backpack")
		local ok, objects = pcall(function()
			return game:GetObjects("rbxassetid://" .. assetId)
		end)

		if not ok or not objects or not objects[1] then
			warn("[ADMIN PANEL] erro ao carregar SPEED COIL: " .. tostring(objects))
			loadingTool = false
			return
		end

		local obj = objects[1]
		local tool = obj:IsA("Tool") and obj or obj:FindFirstChildWhichIsA("Tool", true)
		if not tool then
			warn("[ADMIN PANEL] SPEED COIL: ferramenta não encontrada")
			obj:Destroy()
			loadingTool = false
			return
		end

		captureBaseSpeed()

		tool.Equipped:Connect(function()
			playSound(SPEED_COIL_SOUND_ID)
			applySpeed()
		end)

		tool.Unequipped:Connect(function()
			restoreSpeed()
		end)

		tool.Parent = backpack
		tool_ = tool
		loadingTool = false
	end

	Players.LocalPlayer.CharacterAdded:Connect(function()
		restoreSpeed()
		if on_ then
			tool_ = nil
			task.wait(1)
			captureBaseSpeed()
			give()
		end
	end)

	return function(on)
		on_ = on
		if on then
			give()
		else
			restoreSpeed()
			if tool_ then
				tool_:Destroy()
				tool_ = nil
			end
		end
	end
end

-- RAINBOW COIL: RGB na ferramenta + trilha presa à própria coil
local function makeRainbowCoilAction(assetId)
	local on_ = false
	local tool_ = nil
	local loadingTool = false

	local colorConnection = nil
	local trail = nil
	local attachment0 = nil
	local attachment1 = nil
	local hue = 0

	local function stopEffects()
		if colorConnection then
			colorConnection:Disconnect()
			colorConnection = nil
		end

		if trail then
			trail:Destroy()
			trail = nil
		end

		if attachment0 then
			attachment0:Destroy()
			attachment0 = nil
		end

		if attachment1 then
			attachment1:Destroy()
			attachment1 = nil
		end

		restoreGravity("RAINBOW COIL")
	end

	local function findCoilPart(tool)
		local bestPart = nil
		local bestSize = 0

		for _, obj in ipairs(tool:GetDescendants()) do
			if obj:IsA("BasePart") then
				local size = obj.Size.Magnitude
				if size > bestSize then
					bestSize = size
					bestPart = obj
				end
			end
		end

		return bestPart
	end

	local function createTrail()
		stopEffects()

		local character = Players.LocalPlayer.Character
		local humanoid = character and character:FindFirstChildOfClass("Humanoid")

		if not humanoid or not tool_ then
			return
		end

		local coilPart = tool_:FindFirstChild("Handle", true)
		if not coilPart or not coilPart:IsA("BasePart") then
			coilPart = findCoilPart(tool_)
		end

		if not coilPart then
			warn("[ADMIN PANEL] não foi encontrada uma peça na Rainbow Coil")
			return
		end

		-- Os attachments ficam na própria ferramenta.
		local size = coilPart.Size
		local axis

		if size.X >= size.Y and size.X >= size.Z then
			axis = Vector3.new(size.X * 0.5, 0, 0)
		elseif size.Y >= size.X and size.Y >= size.Z then
			axis = Vector3.new(0, size.Y * 0.5, 0)
		else
			axis = Vector3.new(0, 0, size.Z * 0.5)
		end

		attachment0 = Instance.new("Attachment")
		attachment0.Name = "RainbowCoilTrailA"
		attachment0.Position = -axis
		attachment0.Parent = coilPart

		attachment1 = Instance.new("Attachment")
		attachment1.Name = "RainbowCoilTrailB"
		attachment1.Position = axis
		attachment1.Parent = coilPart

		trail = Instance.new("Trail")
		trail.Name = "RainbowCoilNeonTrail"
		trail.Attachment0 = attachment0
		trail.Attachment1 = attachment1
		trail.Lifetime = 0.7
		trail.MinLength = 0.05
		trail.FaceCamera = true
		trail.LightEmission = 1
		trail.LightInfluence = 0
		trail.WidthScale = NumberSequence.new({
			NumberSequenceKeypoint.new(0, 1.2),
			NumberSequenceKeypoint.new(1, 0.1),
		})
		trail.Transparency = NumberSequence.new({
			NumberSequenceKeypoint.new(0, 0),
			NumberSequenceKeypoint.new(1, 0.15),
		})
		trail.Enabled = false
		trail.Parent = coilPart

		applyGravity("RAINBOW COIL", 0.25)

		colorConnection = RunService.Heartbeat:Connect(function(deltaTime)
			hue = (hue + deltaTime * 0.35) % 1
			local color1 = Color3.fromHSV(hue, 1, 1)
			local color2 = Color3.fromHSV((hue + 0.25) % 1, 1, 1)
			local color3 = Color3.fromHSV((hue + 0.5) % 1, 1, 1)
			local color4 = Color3.fromHSV((hue + 0.75) % 1, 1, 1)

			-- Muda a cor de todas as peças da coil.
			if tool_ and tool_.Parent then
				for _, part in ipairs(tool_:GetDescendants()) do
					if part:IsA("BasePart") then
						part.Material = Enum.Material.Neon
						part.Color = color1
					end
				end
			end

			-- A trilha também recebe as cores RGB.
			if trail and trail.Parent then
				trail.Color = ColorSequence.new({
					ColorSequenceKeypoint.new(0, color1),
					ColorSequenceKeypoint.new(0.25, color2),
					ColorSequenceKeypoint.new(0.5, color3),
					ColorSequenceKeypoint.new(0.75, color4),
					ColorSequenceKeypoint.new(1, color1),
				})

				trail.Enabled = humanoid.MoveDirection.Magnitude > 0.05
			end
		end)
	end

	local function give()
		if loadingTool or (tool_ and tool_.Parent) then return end
		loadingTool = true

		local lp = Players.LocalPlayer
		local backpack = lp:WaitForChild("Backpack")

		local ok, objects = pcall(function()
			return game:GetObjects("rbxassetid://" .. assetId)
		end)

		if not ok or not objects or not objects[1] then
			warn("[ADMIN PANEL] erro ao carregar RAINBOW COIL: " .. tostring(objects))
			loadingTool = false
			return
		end

		local obj = objects[1]
		local tool = obj:IsA("Tool") and obj or obj:FindFirstChildWhichIsA("Tool", true)

		if not tool then
			warn("[ADMIN PANEL] RAINBOW COIL: ferramenta não encontrada")
			obj:Destroy()
			loadingTool = false
			return
		end

		tool.Equipped:Connect(function()
			playCoilSound()
			createTrail()
		end)

		tool.Unequipped:Connect(function()
			stopEffects()
		end)

		tool.Parent = backpack
		tool_ = tool
		loadingTool = false
	end

	Players.LocalPlayer.CharacterAdded:Connect(function()
		stopEffects()

		if tool_ then
			tool_:Destroy()
			tool_ = nil
		end

		if on_ then
			task.wait(1)
			give()
		end
	end)

	return function(on)
		on_ = on

		if on then
			give()
		else
			stopEffects()

			if tool_ then
				tool_:Destroy()
				tool_ = nil
			end
		end
	end
end

Actions["GRAVITY COIL"] = makeCoilAction("GRAVITY COIL", 16688968, 0.25)
Actions["SNOWY COIL"] = makeCoilAction("SNOWY COIL", 186868758, 0.10)
Actions["SPEED COIL"] = makeSpeedCoilAction(SPEED_COIL_GEAR_ID, SPEED_COIL_SPEED)
Actions["RAINBOW COIL"] = makeRainbowCoilAction(RAINBOW_COIL_ID)

-- Envio automático no chat ao clicar num mapa
local CHAT_PREFIX = "/Map "
local CHAT_NAMES = {
	["MIL BASE"] = "MilBase",
}

local function chatName(display)
	if CHAT_NAMES[display] then return CHAT_NAMES[display] end
	local out = {}
	for word in display:gmatch("[%w]+") do
		out[#out + 1] = word:sub(1, 1):upper() .. word:sub(2):lower()
	end
	return table.concat(out)
end

local function sendChat(msg)
	if TextChatService.ChatVersion == Enum.ChatVersion.TextChatService then
		local channels = TextChatService:FindFirstChild("TextChannels")
		local general = channels and channels:FindFirstChild("RBXGeneral")
		if general then
			general:SendAsync(msg)
			return true
		end
	end

	local events = ReplicatedStorage:FindFirstChild("DefaultChatSystemChatEvents")
	local say = events and events:FindFirstChild("SayMessageRequest")
	if say then
		say:FireServer(msg, "All")
		return true
	end

	warn("[ADMIN PANEL] chat não encontrado")
	return false
end

local MapActions = {}
for _, n in ipairs(MAPS) do
	MapActions[n] = function()
		sendChat(CHAT_PREFIX .. chatName(n))
	end
end

-- Medidas e cores
local SIZE = 450
local CENTER_SIZE = 125
local BTN_SIZE = 64
local RADIUS = 175
local COLOR_OFF = Color3.fromRGB(32, 32, 32)
local COLOR_ON = Color3.fromRGB(95, 95, 95)

local gui = Instance.new("ScreenGui")
gui.Name = "AdminPanelRadial"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.Parent = parent

local function round(obj)
	local c = Instance.new("UICorner")
	c.CornerRadius = UDim.new(1, 0)
	c.Parent = obj
end

local function label(parentObj, text, size, font, pos, sz, color)
	local l = Instance.new("TextLabel")
	l.BackgroundTransparency = 1
	l.Font = font
	l.Text = text
	l.TextSize = size
	l.TextColor3 = color or Color3.new(1, 1, 1)
	l.Position = pos
	l.Size = sz
	l.Parent = parentObj
	return l
end

-- Fundo grande
local root = Instance.new("Frame")
root.Name = "Root"
root.Size = UDim2.fromOffset(SIZE, SIZE)
root.AnchorPoint = Vector2.new(0.5, 0.5)
root.Position = UDim2.fromScale(0.5, 0.5)
root.BackgroundColor3 = Color3.fromRGB(70, 70, 70)
root.BackgroundTransparency = 0.35
root.BorderSizePixel = 0
root.Parent = gui
round(root)

local ring = Instance.new("UIStroke")
ring.Color = Color3.new(1, 1, 1)
ring.Transparency = 0.8
ring.Thickness = 1
ring.Parent = root

local function newPage(name, visible)
	local f = Instance.new("Frame")
	f.Name = name
	f.AnchorPoint = Vector2.new(0.5, 0.5)
	f.Position = UDim2.fromScale(0.5, 0.5)
	f.Size = UDim2.fromScale(1, 1)
	f.BackgroundTransparency = 1
	f.Visible = visible
	f.Parent = root

	local s = Instance.new("UIScale")
	s.Scale = 1
	s.Parent = f

	return f, s
end

local mainPage, mainScale = newPage("MainPage", true)
local mapsPage, mapsScale = newPage("MapsPage", false)
mapsScale.Scale = 0

local function makeCircle(pg, name, i, count, textSize)
	local angle = math.rad(-90 + (i - 1) * (360 / count) - 180 / count)

	local b = Instance.new("TextButton")
	b.Name = name
	b.Size = UDim2.fromOffset(BTN_SIZE, BTN_SIZE)
	b.AnchorPoint = Vector2.new(0.5, 0.5)
	b.Position = UDim2.new(0.5, math.cos(angle) * RADIUS, 0.5, math.sin(angle) * RADIUS)
	b.BackgroundColor3 = COLOR_OFF
	b.BackgroundTransparency = 0
	b.AutoButtonColor = false
	b.Font = Enum.Font.GothamBold
	b.Text = name
	b.TextColor3 = Color3.new(1, 1, 1)
	b.TextSize = textSize
	b.TextWrapped = true
	b.BorderSizePixel = 0
	b.Parent = pg
	b:SetAttribute("Angle", angle)

	round(b)
	return b
end

-- Centro do painel
local center = Instance.new("Frame")
center.Name = "Center"
center.Size = UDim2.fromOffset(CENTER_SIZE, CENTER_SIZE)
center.AnchorPoint = Vector2.new(0.5, 0.5)
center.Position = UDim2.fromScale(0.5, 0.5)
center.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
center.BorderSizePixel = 0
center.ZIndex = 5
center.Parent = root
round(center)

local title = label(center, "ADMIN PANEL", 13, Enum.Font.GothamBold,
	UDim2.new(0, 0, 0.5, -25), UDim2.new(1, 0, 0, 20))
title.ZIndex = 6

local info = label(center, "FPS: -- | PING: -- ms", 8, Enum.Font.Gotham,
	UDim2.new(0, 0, 0.5, -5), UDim2.new(1, 0, 0, 14), Color3.fromRGB(200, 200, 200))
info.ZIndex = 6

-- Perfil do jogador
local lp = Players.LocalPlayer

local profile = Instance.new("Frame")
profile.BackgroundTransparency = 1
profile.Size = UDim2.fromOffset(90, 58)
profile.AnchorPoint = Vector2.new(0.5, 0)
profile.Position = UDim2.new(0.5, 0, 0.5, 10)
profile.ZIndex = 6
profile.Parent = center

local avatar = Instance.new("ImageLabel")
avatar.BackgroundTransparency = 1
avatar.Size = UDim2.fromOffset(32, 32)
avatar.AnchorPoint = Vector2.new(0.5, 0)
avatar.Position = UDim2.new(0.5, 0, 0, 0)
avatar.ZIndex = 6
avatar.Parent = profile
round(avatar)

local nick = label(profile, lp.DisplayName, 9, Enum.Font.GothamBold,
	UDim2.new(0, 0, 0.5, 4), UDim2.fromOffset(90, 12))
nick.AnchorPoint = Vector2.new(0.5, 0)
nick.Position = UDim2.new(0.5, 0, 0.5, 4)
nick.Size = UDim2.fromOffset(84, 12)
nick.ZIndex = 6
nick.Parent = profile

local nickLimit = Instance.new("UITextSizeConstraint")
nickLimit.MaxTextSize = 10
nickLimit.MinTextSize = 5
nickLimit.Parent = nick

task.spawn(function()
	local ok, img = pcall(function()
		return Players:GetUserThumbnailAsync(lp.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size100x100)
	end)

	if ok and img then
		avatar.Image = img
	end
end)

-- Barra de carregamento
local barBg = Instance.new("Frame")
barBg.Size = UDim2.fromOffset(88, 6)
barBg.AnchorPoint = Vector2.new(0.5, 0)
barBg.Position = UDim2.new(0.5, 0, 0.5, -4)
barBg.BackgroundColor3 = Color3.fromRGB(70, 70, 70)
barBg.BorderSizePixel = 0
barBg.Visible = false
barBg.ZIndex = 6
barBg.Parent = center
round(barBg)

local barFill = Instance.new("Frame")
barFill.Size = UDim2.fromScale(0, 1)
barFill.BackgroundColor3 = Color3.new(1, 1, 1)
barFill.BorderSizePixel = 0
barFill.ZIndex = 7
barFill.Parent = barBg
round(barFill)

local pct = label(center, "0%", 9, Enum.Font.GothamBold,
	UDim2.new(0, 0, 0.5, 6), UDim2.new(1, 0, 0, 14), Color3.fromRGB(210, 210, 210))
pct.Visible = false
pct.ZIndex = 6

-- Paginação
local pager = Instance.new("Frame")
pager.BackgroundTransparency = 1
pager.Position = UDim2.new(0, 0, 0.5, -10)
pager.Size = UDim2.new(1, 0, 0, 20)
pager.Visible = false
pager.ZIndex = 6
pager.Parent = center

local function pagerBtn(text, x)
	local b = Instance.new("TextButton")
	b.BackgroundTransparency = 1
	b.Font = Enum.Font.GothamBold
	b.Text = text
	b.TextSize = 16
	b.TextColor3 = Color3.new(1, 1, 1)
	b.Size = UDim2.fromOffset(28, 20)
	b.Position = UDim2.new(0.5, x, 0, 0)
	b.ZIndex = 7
	b.Parent = pager
	return b
end

local prevBtn = pagerBtn("<", -48)
local nextBtn = pagerBtn(">", 20)

local pageLabel = label(pager, "1/1", 11, Enum.Font.GothamBold,
	UDim2.new(0.5, -20, 0, 0), UDim2.fromOffset(40, 20))
pageLabel.ZIndex = 7

local backBtn = Instance.new("TextButton")
backBtn.BackgroundTransparency = 1
backBtn.Font = Enum.Font.GothamBold
backBtn.Text = "VOLTAR"
backBtn.TextSize = 9
backBtn.TextColor3 = Color3.fromRGB(200, 200, 200)
backBtn.Size = UDim2.new(1, 0, 0, 16)
backBtn.Position = UDim2.new(0, 0, 0.5, 16)
backBtn.Visible = false
backBtn.ZIndex = 7
backBtn.Parent = center

-- Listas MAP, SHERIFF e MURDERER
local function playerNames()
	local t = {}

	for _, p in ipairs(Players:GetPlayers()) do
		t[#t + 1] = p.Name
	end

	table.sort(t, function(x, y)
		return x:lower() < y:lower()
	end)

	return t
end

local LISTS = {
	MAP = {
		title = "MAPS",
		items = function() return MAPS end,
		onPick = function(n) MapActions[n]() end,
	},

	SHERIFF = {
		title = "SHERIFF",
		dynamic = true,
		items = playerNames,
		onPick = function(n) sendChat("/sheriff " .. n) end,
	},

	MURDERER = {
		title = "MURDERER",
		dynamic = true,
		items = playerNames,
		onPick = function(n) sendChat("/murderer " .. n) end,
	},
}

local currentList = nil
local page = 1
local totalPages = 1
local mapCooldown = false

local function renderList()
	for _, c in ipairs(mapsPage:GetChildren()) do
		if c:IsA("TextButton") then
			c:Destroy()
		end
	end

	if not currentList then return end

	local items = currentList.items()
	totalPages = math.max(1, math.ceil(#items / PER_PAGE))
	page = math.clamp(page, 1, totalPages)

	local first = (page - 1) * PER_PAGE + 1
	local last = math.min(page * PER_PAGE, #items)
	local count = last - first + 1

	for i = first, last do
		local name = items[i]
		local b = makeCircle(mapsPage, name, i - first + 1, count, 9)
		b.TextScaled = true

		local pad = Instance.new("UIPadding")
		pad.PaddingLeft = UDim.new(0, 7)
		pad.PaddingRight = UDim.new(0, 7)
		pad.PaddingTop = UDim.new(0, 7)
		pad.PaddingBottom = UDim.new(0, 7)
		pad.Parent = b

		local limit = Instance.new("UITextSizeConstraint")
		limit.MaxTextSize = 10
		limit.MinTextSize = 5
		limit.Parent = b

		local list = currentList

		b.MouseButton1Click:Connect(function()
			if mapCooldown then return end

			mapCooldown = true
			b.BackgroundColor3 = COLOR_ON
			pcall(list.onPick, name)

			task.delay(1.2, function()
				mapCooldown = false
				if b.Parent then
					b.BackgroundColor3 = COLOR_OFF
				end
			end)
		end)
	end

	pageLabel.Text = page .. "/" .. totalPages
end

prevBtn.MouseButton1Click:Connect(function()
	if page > 1 then
		page -= 1
		renderList()
	end
end)

nextBtn.MouseButton1Click:Connect(function()
	if page < totalPages then
		page += 1
		renderList()
	end
end)

local function refreshPlayers()
	if currentList and currentList.dynamic and mapsPage.Visible then
		renderList()
	end
end

Players.PlayerAdded:Connect(function()
	task.defer(refreshPlayers)
end)

Players.PlayerRemoving:Connect(function()
	task.defer(refreshPlayers)
end)

-- Transição
local busy = true
local loading = true

local function tween(obj, t, props, style, dir)
	local tw = TweenService:Create(obj,
		TweenInfo.new(t, style or Enum.EasingStyle.Quad, dir or Enum.EasingDirection.Out),
		props)

	tw:Play()
	return tw
end

local function openList(key)
	if busy then return end
	busy = true

	currentList = LISTS[key]
	page = 1
	renderList()

	tween(mainScale, 0.3, {Scale = 0}, Enum.EasingStyle.Quad, Enum.EasingDirection.In).Completed:Wait()

	mainPage.Visible = false
	title.Text = currentList.title
	info.Visible = false
	profile.Visible = false
	pager.Visible = true
	backBtn.Visible = true

	mapsScale.Scale = 0
	mapsPage.Visible = true

	tween(mapsScale, 0.4, {Scale = 1}, Enum.EasingStyle.Back).Completed:Wait()
	busy = false
end

local function closeMaps()
	if busy then return end
	busy = true

	tween(mapsScale, 0.3, {Scale = 0}, Enum.EasingStyle.Quad, Enum.EasingDirection.In).Completed:Wait()

	mapsPage.Visible = false
	title.Text = "ADMIN PANEL"
	info.Visible = true
	profile.Visible = true
	pager.Visible = false
	backBtn.Visible = false

	mainScale.Scale = 0
	mainPage.Visible = true

	tween(mainScale, 0.4, {Scale = 1}, Enum.EasingStyle.Back).Completed:Wait()
	busy = false
end

backBtn.MouseButton1Click:Connect(function()
	task.spawn(closeMaps)
end)

-- Página principal
for i, name in ipairs(NAMES) do
	local b = makeCircle(mainPage, name, i, #NAMES, 9)
	local state = false

	local stroke = Instance.new("UIStroke")
	stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
	stroke.Color = Color3.fromRGB(0, 255, 90)
	stroke.Thickness = 3
	stroke.Enabled = false
	stroke.Parent = b

	b.MouseButton1Click:Connect(function()
		if loading then return end

		if LISTS[name] then
			task.spawn(openList, name)
			return
		end

		state = not state
		stroke.Enabled = state

		local ok, err = pcall(Actions[name], state)
		if not ok then
			warn("[ADMIN PANEL] erro em " .. name .. ": " .. tostring(err))
		end
	end)
end

-- FPS / PING
local frames, last = 0, os.clock()

RunService.RenderStepped:Connect(function()
	frames += 1
	local now = os.clock()

	if now - last >= 1 then
		local ping = 0

		pcall(function()
			ping = math.floor(Stats.Network.ServerStatsItem["Data Ping"]:GetValue())
		end)

		info.Text = ("FPS: %d | PING: %d ms"):format(frames, ping)
		frames, last = 0, now
	end
end)

-- Arrastar pelo círculo central
local dragging, dragStart, startPos

center.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then

		dragging = true
		dragStart = input.Position
		startPos = root.Position

		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then
				dragging = false
			end
		end)
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
		or input.UserInputType == Enum.UserInputType.Touch) then

		local d = input.Position - dragStart

		root.Position = UDim2.new(
			startPos.X.Scale, startPos.X.Offset + d.X,
			startPos.Y.Scale, startPos.Y.Offset + d.Y
		)
	end
end)

-- Intro: círculos girando + barra de carregamento
task.spawn(function()
	local SPINS = 3
	local SPIN_TIME = 3.0
	local PULL_START = 2.6
	local PULL_TIME = 0.6
	local LOAD_TIME = 3.5
	local RELEASE_TIME = 0.7
	local MIN_R = 0.05
	local END_TIME = LOAD_TIME + RELEASE_TIME

	title.Text = "CARREGANDO"
	info.Visible = false
	profile.Visible = false
	barBg.Visible = true
	pct.Visible = true
	mainScale.Scale = 0

	tween(mainScale, 0.5, {Scale = 1}, Enum.EasingStyle.Back)

	local function radiusFactor(e)
		if e < PULL_START then
			return 1
		elseif e < PULL_START + PULL_TIME then
			local u = (e - PULL_START) / PULL_TIME
			return 1 - (1 - MIN_R) * (u * u)
		elseif e < LOAD_TIME then
			return MIN_R
		else
			local u = math.clamp((e - LOAD_TIME) / RELEASE_TIME, 0, 1)
			local c1 = 1.70158
			local c3 = c1 + 1
			local back = 1 + c3 * (u - 1) ^ 3 + c1 * (u - 1) ^ 2
			return MIN_R + (1 - MIN_R) * back
		end
	end

	local start = os.clock()
	local conn

	conn = RunService.RenderStepped:Connect(function()
		local e = os.clock() - start

		local ts = math.clamp(e / SPIN_TIME, 0, 1)
		local offset = (1 - (1 - (1 - ts) ^ 3)) * math.rad(360 * SPINS)
		local r = RADIUS * radiusFactor(e)

		for _, b in ipairs(mainPage:GetChildren()) do
			if b:IsA("TextButton") then
				local a = b:GetAttribute("Angle") + offset
				b.Position = UDim2.new(0.5, math.cos(a) * r, 0.5, math.sin(a) * r)
			end
		end

		local t = math.clamp(e / LOAD_TIME, 0, 1)
		barFill.Size = UDim2.fromScale(t, 1)
		pct.Text = math.floor(t * 100) .. "%"

		if e >= END_TIME then
			conn:Disconnect()

			for _, b in ipairs(mainPage:GetChildren()) do
				if b:IsA("TextButton") then
					local a = b:GetAttribute("Angle")
					b.Position = UDim2.new(0.5, math.cos(a) * RADIUS, 0.5, math.sin(a) * RADIUS)
				end
			end

			barBg.Visible = false
			pct.Visible = false
			title.Text = "ADMIN PANEL"
			info.Visible = true
			profile.Visible = true
			loading = false
			busy = false
		end
	end)
end)
