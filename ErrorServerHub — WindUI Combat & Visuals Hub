-- Hub: ErrorServerHub | Developer: ErrorServer | UI: WindUI
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local HttpService = game:GetService("HttpService")

local HUB_META = {
	Name = "ErrorServerHub",
	Developer = "ErrorServer",
	Version = "2.2.0",
	ToggleKey = Enum.KeyCode.RightShift,
}

local WINDUI_URL = "https://cdn.rblxscripts.net/ui-libraries/windui/125b5dc3e5f02baf.lua"

local CONFIG = {
	EnforceServerGates = false,
	UI = {
		OpenOnStart = true,
		Scale = 1,
		WindUIUrl = WINDUI_URL,
		Theme = "Dark",
		ShowFovCircle = true,
	},
	Filters = {
		IgnoreFriends = true,
	},
	ESP = {
		Enabled = true, Boxes = true, Names = true,
		Skeleton = true, HeadOutline = true, Tracers = false,
		TeamCheck = true, HealthBar = true, Distance = true, WallCheck = true,
		MaxDistance = 500, RefreshRate = 240,
		Red = 255, Green = 105, Blue = 190,
		Color = Color3.fromRGB(255, 105, 190),
	},
	Aimbot = {
		Enabled = true, FOV = 150, Speed = 65, MaxDistance = 350,
		TeamCheck = true, WallCheck = true, AliveCheck = true,
		AimKey = "MouseButton2",
		TargetPart = "Head", -- "Head" или "HumanoidRootPart"
		ReacquireDelay = 0.12, GraceTime = 0.12, KillDelay = 0.2, KillImmunityTime = 1.5,
		MaxPitch = 80, TeleportJump = 120,
		FireRateMod = false, FireRate = 3,
		AutoFire = false, InfAmmo = false,
		MagicBullet = false, MagicDamage = 100,
	},
	Rage = {
		Enabled = false, FollowDistance = 2.5, HeightOffset = 0,
		SwitchDelay = 0.15, RelativeSkyHeight = 45, MaxYDiff = 35,
		ForcePhysics = true, SnapCamera = true,
	},
	Move = { Walk = false, WalkSpeed = 32, Fly = false, FlySpeed = 60, Noclip = false, Spin = false },
}

local player = Players.LocalPlayer
local env = (type(getgenv) == "function" and getgenv()) or _G
env.__errorserver_hub = {
	Name = HUB_META.Name,
	Developer = HUB_META.Developer,
	Version = HUB_META.Version,
	UI = "WindUI",
	Keyless = true,
}

---------------------------------------------------------------- STATE

local espList = {}
local target = nil
local immuneUntil = {}
local friendCache = {}
local connections = {}
local savedConfigs = {}

local rageTarget, rageSwitchAt, wasRageActive, savedAutoRotate, lastRageTargetPos = nil, 0, false, nil, nil
local originalFireRates, lastAutoFire = {}, 0
local originalAmmoValues, maxAmmoValues = {}, {}
local originalDamageValues = {}
local magicFireConn, characterHookConn = nil, nil

local applyFireRate, restoreAllFireRates, restoreAllAmmo, applyMagicBullet, patchMagicDamage
local unloadHub

---------------------------------------------------------------- HELPERS

local function make(class, props, parent)
	local inst = Instance.new(class)
	for k, v in props do inst[k] = v end
	inst.Parent = parent
	return inst
end

local function corner(parent, radius)
	make("UICorner", { CornerRadius = radius or UDim.new(0, 8) }, parent)
end

local function isFriend(other)
	if not CONFIG.Filters.IgnoreFriends or not other then return false end
	if friendCache[other.UserId] ~= nil then return friendCache[other.UserId] end
	local ok, res = pcall(function() return player:IsFriendsWith(other.UserId) end)
	friendCache[other.UserId] = ok and res == true or false
	return friendCache[other.UserId]
end

local function isImmune(other)
	local t = immuneUntil[other]
	return t ~= nil and os.clock() < t
end

local function isEnemy(other)
	if other == player then return false end
	if isFriend(other) then return false end
	if CONFIG.Aimbot.TeamCheck and player.Team ~= nil and other.Team == player.Team then return false end
	return true
end

local function showOnEsp(other)
	if other == player then return false end
	if isFriend(other) then return false end
	if CONFIG.ESP.TeamCheck and player.Team ~= nil and other.Team == player.Team then return false end
	return true
end

local function isAlive(other)
	local char = other.Character
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	return hum ~= nil and hum.Health > 0 and hum:GetState() ~= Enum.HumanoidStateType.Dead
end

local function getParts(other)
	local char = other.Character
	if not char then return end
	local hum = char:FindFirstChildOfClass("Humanoid")
	local root = char:FindFirstChild("HumanoidRootPart")
	local head = char:FindFirstChild("Head")
	if hum and root and head then return char, root, head end
end

local function getAimPoint(other)
	local char, root, head = getParts(other)
	if not char then return nil end
	if CONFIG.Aimbot.TargetPart == "HumanoidRootPart" and root then
		return root
	end
	return head or root
end

local function isSkyCorpse(root, myY)
	if not root then return true end
	return (root.Position.Y - (myY or 0)) > CONFIG.Rage.RelativeSkyHeight
end

local function targetStillValid(other)
	if not other or other.Parent ~= Players then return false end
	if isFriend(other) then return false end
	local char, root = getParts(other)
	if not char or not isAlive(other) then return false end
	local myRoot = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
	return not isSkyCorpse(root, myRoot and myRoot.Position.Y or 0)
end

local function canLock(other, camera)
	if not isEnemy(other) or isImmune(other) then return false end
	if CONFIG.Aimbot.AliveCheck and not isAlive(other) then return false end
	local char, root, head = getParts(other)
	local aimPart = getAimPoint(other)
	local myChar = player.Character
	local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
	if not aimPart or not head or not myRoot or isSkyCorpse(root, myRoot.Position.Y) then return false end
	local dist = (root.Position - myRoot.Position).Magnitude
	if dist > CONFIG.Aimbot.MaxDistance then return false end
	if CONFIG.Aimbot.WallCheck and not CONFIG.Aimbot.MagicBullet then
		local params = RaycastParams.new()
		params.FilterType = Enum.RaycastFilterType.Exclude
		params.FilterDescendantsInstances = { myChar, camera }
		local origin = camera.CFrame.Position
		local dir = aimPart.Position - origin
		if dir.Magnitude > 0.01 then
			local hit = workspace:Raycast(origin, dir, params)
			if hit and not hit.Instance:IsDescendantOf(char) then return false end
		end
	end
	return true, dist, aimPart
end

local function inFov(part, camera, fov)
	local point, onScreen = camera:WorldToViewportPoint(part.Position)
	if not onScreen then return false end
	local center = camera.ViewportSize * 0.5
	return (Vector2.new(point.X, point.Y) - center).Magnitude <= fov
end

local function findTarget(camera, fov)
	local best, bestScore = nil, math.huge
	local center = camera.ViewportSize * 0.5
	for _, other in Players:GetPlayers() do
		local ok, dist, aimPart = canLock(other, camera)
		if ok and inFov(aimPart, camera, fov) then
			local screenPt = camera:WorldToViewportPoint(aimPart.Position)
			local screenDist = (Vector2.new(screenPt.X, screenPt.Y) - center).Magnitude
			local score = screenDist + dist * 0.15
			if score < bestScore then
				best, bestScore = other, score
			end
		end
	end
	return best
end

local function findNearestEnemy()
	local myRoot = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
	if not myRoot then return nil end
	local best, bestDist = nil, math.huge
	for _, other in Players:GetPlayers() do
		local char, root, head = getParts(other)
		if char and isEnemy(other) and isAlive(other) and not isImmune(other) and not isSkyCorpse(root, myRoot.Position.Y) then
			local d = (root.Position - myRoot.Position).Magnitude
			if d < bestDist then best, bestDist = other, d end
		end
	end
	return best
end

local function findRageTarget(camera, exclude)
	local myRoot = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
	if not myRoot then return nil end
	local best, bestDist = nil, math.huge
	for _, other in Players:GetPlayers() do
		if other == exclude then continue end
		local char, root, head = getParts(other)
		if char and isEnemy(other) and isAlive(other) and not isImmune(other) and not isSkyCorpse(root, myRoot.Position.Y) then
			if math.abs(root.Position.Y - myRoot.Position.Y) <= CONFIG.Rage.MaxYDiff then
				local d = (root.Position - myRoot.Position).Magnitude
				if d < bestDist then best, bestDist = other, d end
			end
		end
	end
	return best
end

local function normalizeKeyName(raw)
	if typeof(raw) == "EnumItem" then return raw.Name end
	local s = tostring(raw or "MouseButton2")
	local map = {
		RMB = "MouseButton2", RightMouse = "MouseButton2", RightMouseButton = "MouseButton2",
		LMB = "MouseButton1", LeftMouse = "MouseButton1", LeftMouseButton = "MouseButton1",
		MMB = "MouseButton3", MiddleMouse = "MouseButton3",
	}
	return map[s] or s
end

local function isAimHeld()
	local key = normalizeKeyName(CONFIG.Aimbot.AimKey)
	if string.sub(key, 1, 11) == "MouseButton" then
		local ok, t = pcall(function() return Enum.UserInputType[key] end)
		return ok and t and UserInputService:IsMouseButtonPressed(t) or false
	end
	local ok, kc = pcall(function() return Enum.KeyCode[key] end)
	return ok and kc and UserInputService:IsKeyDown(kc) and not UserInputService:GetFocusedTextBox() or false
end

---------------------------------------------------------------- WINDUI ADAPTER

local function callMethod(obj, names, ...)
	if type(obj) ~= "table" then return false, nil end
	for _, name in names do
		local fn = obj[name]
		if type(fn) == "function" then
			local ok, res = pcall(fn, obj, ...)
			if ok then return true, res end
		end
	end
	return false, nil
end

local function setClipboardSafe(text)
	local cb = (type(setclipboard) == "function" and setclipboard)
		or (type(toclipboard) == "function" and toclipboard)
		or (type(getgenv) == "function" and getgenv().setclipboard)
	if cb then
		pcall(cb, text)
		return true
	end
	return false
end

local function buildWindUIAdapter()
	local adapter = {
		tabs = {},
		mode = "Fallback",
		notify = function(title, msg) warn("[" .. tostring(title) .. "] " .. tostring(msg)) end,
		setVisible = function() end,
		setTheme = function() end,
		destroy = function() end,
	}

	local loader = (type(loadstring) == "function" and loadstring) or (type(getgenv) == "function" and getgenv().loadstring)
	local httpGet = (type(game.HttpGet) == "function" and function(u) return game:HttpGet(u) end)
		or (type(syn) == "table" and type(syn.request) == "function" and function(u)
			return syn.request({ Url = u, Method = "GET" }).Body
		end)

	local wind = nil
	if loader and httpGet and CONFIG.UI.WindUIUrl ~= "" then
		local ok, mod = pcall(function()
			local src = httpGet(CONFIG.UI.WindUIUrl)
			return loader(src)()
		end)
		if ok and type(mod) == "table" then
			wind = mod
		end
	end

	if wind then
		adapter.mode = "WindUI"
		local okWin, win = callMethod(wind, { "CreateWindow", "Window" }, {
			Title = HUB_META.Name,
			Icon = "solar:shield-check-bold",
			Author = "by " .. HUB_META.Developer,
			Folder = HUB_META.Name,
			Size = UDim2.fromOffset(620, 440),
			Transparent = true,
			Theme = CONFIG.UI.Theme,
			KeySystem = false,
		})

		if okWin and win then
			adapter.notify = function(title, content)
				callMethod(wind, { "Notify" }, { Title = title, Content = tostring(content), Duration = 3 })
			end
			local isOpen = CONFIG.UI.OpenOnStart
			adapter.setVisible = function(state)
				isOpen = state
				callMethod(win, { "Toggle", "SetVisible" }, state)
			end
			adapter.setTheme = function(themeName)
				CONFIG.UI.Theme = themeName
				callMethod(wind, { "SetTheme" }, themeName)
			end

			function adapter:CreateTab(name, icon)
				local okTab, tab = callMethod(win, { "Tab", "CreateTab", "AddTab" }, { Title = name, Icon = icon or "lucide:layers" })
				if not okTab or not tab then okTab, tab = callMethod(win, { "Tab", "CreateTab", "AddTab" }, name) end
				local entry = { raw = tab, visible = true }
				self.tabs[name] = entry
				return {
					Toggle = function(_, label, default, cb)
						callMethod(tab, { "Toggle", "AddToggle" }, { Title = label, Value = default == true, Default = default == true, Callback = function(v) if cb then cb(v == true) end end })
					end,
					Slider = function(_, label, minV, maxV, default, cb)
						callMethod(tab, { "Slider", "AddSlider" }, {
							Title = label, Step = 1, Value = { Min = minV, Max = maxV, Default = default },
							Min = minV, Max = maxV, Default = default,
							Callback = function(v)
								local num = type(v) == "table" and (v.Value or v.Default) or v
								if type(num) == "number" and cb then cb(num) end
							end,
						})
					end,
					Button = function(_, label, cb)
						callMethod(tab, { "Button", "AddButton" }, { Title = label, Callback = function() if cb then cb() end end })
					end,
					Input = function(_, label, placeholder, cb)
						callMethod(tab, { "Input", "AddInput" }, { Title = label, Placeholder = placeholder, Callback = function(txt) if cb then cb(tostring(txt or "")) end end })
					end,
					Keybind = function(_, label, currentKey, cb)
						callMethod(tab, { "Keybind", "AddKeybind" }, { Title = label, Value = currentKey, Callback = function(k) if cb then cb(normalizeKeyName(k)) end end })
					end,
					Label = function(_, text)
						callMethod(tab, { "Paragraph", "Label", "Section" }, { Title = text })
					end,
				}
			end

			function adapter:SetTabVisible(name, visible)
				local entry = self.tabs[name]
				if entry then entry.visible = visible; callMethod(entry.raw, { "SetVisible" }, visible) end
			end

			function adapter:destroy() callMethod(win, { "Destroy", "Close" }) end
			return adapter
		end
	end

	-- Fallback OLED UI
	local gui = make("ScreenGui", { Name = "ErrorServerHubFallback", IgnoreGuiInset = true, ResetOnSpawn = false, ZIndexBehavior = Enum.ZIndexBehavior.Sibling, DisplayOrder = 120 }, player:WaitForChild("PlayerGui"))
	local toggleBtn = make("TextButton", { Position = UDim2.fromOffset(18, 18), Size = UDim2.fromOffset(164, 36), BackgroundColor3 = Color3.fromRGB(14, 16, 22), Text = "ErrorServerHub", Font = Enum.Font.GothamBold, TextSize = 13, TextColor3 = Color3.new(1, 1, 1), ZIndex = 300 }, gui)
	corner(toggleBtn, UDim.new(0, 10)); make("UIStroke", { Color = Color3.fromRGB(95, 165, 255), Thickness = 1.2 }, toggleBtn)
	local panel = make("Frame", { Position = UDim2.fromOffset(18, 64), Size = UDim2.fromOffset(660, 420), BackgroundColor3 = Color3.fromRGB(8, 10, 15), Visible = CONFIG.UI.OpenOnStart, ZIndex = 20 }, gui)
	corner(panel, UDim.new(0, 14)); make("UIStroke", { Color = Color3.fromRGB(95, 165, 255), Thickness = 1.2 }, panel)
	local sidebar = make("ScrollingFrame", { Position = UDim2.fromOffset(10, 52), Size = UDim2.new(0, 146, 1, -62), BackgroundColor3 = Color3.fromRGB(15, 18, 26), BorderSizePixel = 0, CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y, ZIndex = 22 }, panel)
	corner(sidebar, UDim.new(0, 10)); make("UIListLayout", { Padding = UDim.new(0, 6) }, sidebar)
	local host = make("Frame", { Position = UDim2.fromOffset(166, 52), Size = UDim2.new(1, -176, 1, -62), BackgroundTransparency = 1, ZIndex = 22 }, panel)
	make("TextLabel", { Position = UDim2.fromOffset(16, 12), Size = UDim2.new(1, -32, 0, 28), BackgroundTransparency = 1, TextXAlignment = Enum.TextXAlignment.Left, Text = HUB_META.Name .. " • by " .. HUB_META.Developer .. " (Fallback)", Font = Enum.Font.GothamBlack, TextSize = 15, TextColor3 = Color3.new(1, 1, 1), ZIndex = 25 }, panel)
	local isOpen = CONFIG.UI.OpenOnStart
	adapter.setVisible = function(state) isOpen = state; panel.Visible = state; toggleBtn.Text = state and "Hide Hub" or "ErrorServerHub" end
	toggleBtn.Activated:Connect(function() adapter.setVisible(not isOpen) end)
	local function selectTab(name)
		for k, entry in adapter.tabs do entry.page.Visible = (k == name); entry.btn.BackgroundColor3 = (k == name) and Color3.fromRGB(70, 130, 235) or Color3.fromRGB(26, 31, 44) end
	end
	function adapter:CreateTab(name)
		local btn = make("TextButton", { Size = UDim2.new(1, 0, 0, 34), BackgroundColor3 = Color3.fromRGB(26, 31, 44), Text = name, Font = Enum.Font.GothamBold, TextSize = 13, TextColor3 = Color3.new(1, 1, 1), ZIndex = 24 }, sidebar)
		corner(btn, UDim.new(0, 8))
		local page = make("ScrollingFrame", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, BorderSizePixel = 0, CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y, Visible = false, ZIndex = 23 }, host)
		make("UIListLayout", { Padding = UDim.new(0, 8) }, page)
		local entry = { btn = btn, page = page, visible = true }; self.tabs[name] = entry
		btn.Activated:Connect(function() selectTab(name) end)
		if not self._first then self._first = name; selectTab(name) end
		return {
			Toggle = function(_, label, default, cb)
				local st = default == true
				local b = make("TextButton", { Size = UDim2.new(1, 0, 0, 34), BackgroundColor3 = Color3.fromRGB(22, 26, 38), Text = label .. ": " .. (st and "ON" or "OFF"), Font = Enum.Font.GothamMedium, TextSize = 13, TextColor3 = Color3.new(1, 1, 1), ZIndex = 25 }, page)
				corner(b, UDim.new(0, 8)); b.Activated:Connect(function() st = not st; b.Text = label .. ": " .. (st and "ON" or "OFF"); if cb then cb(st) end end)
			end,
			Slider = function(_, label, minV, maxV, default, cb)
				local val = default
				local b = make("TextButton", { Size = UDim2.new(1, 0, 0, 34), BackgroundColor3 = Color3.fromRGB(22, 26, 38), Text = label .. ": " .. val .. " (+5)", Font = Enum.Font.GothamMedium, TextSize = 13, TextColor3 = Color3.new(1, 1, 1), ZIndex = 25 }, page)
				corner(b, UDim.new(0, 8)); b.Activated:Connect(function() val = val + 5; if val > maxV then val = minV end; b.Text = label .. ": " .. val .. " (+5)"; if cb then cb(val) end end)
			end,
			Button = function(_, label, cb)
				local b = make("TextButton", { Size = UDim2.new(1, 0, 0, 34), BackgroundColor3 = Color3.fromRGB(38, 46, 68), Text = label, Font = Enum.Font.GothamBold, TextSize = 13, TextColor3 = Color3.new(1, 1, 1), ZIndex = 25 }, page)
				corner(b, UDim.new(0, 8)); b.Activated:Connect(function() if cb then cb() end end)
			end,
			Input = function(_, label, placeholder, cb)
				local box = make("TextBox", { Size = UDim2.new(1, 0, 0, 34), BackgroundColor3 = Color3.fromRGB(22, 26, 38), PlaceholderText = label .. " (" .. placeholder .. ")", Text = "", Font = Enum.Font.GothamMedium, TextSize = 13, TextColor3 = Color3.new(1, 1, 1), ZIndex = 25 }, page)
				corner(box, UDim.new(0, 8)); box.FocusLost:Connect(function() if cb then cb(box.Text) end end)
			end,
			Keybind = function(_, label, currentKey, cb)
				make("TextLabel", { Size = UDim2.new(1, 0, 0, 28), BackgroundTransparency = 1, TextXAlignment = Enum.TextXAlignment.Left, Text = label .. ": " .. tostring(currentKey), Font = Enum.Font.GothamMedium, TextSize = 12, TextColor3 = Color3.fromRGB(185, 200, 230), ZIndex = 25 }, page)
				if cb then cb(currentKey) end
			end,
			Label = function(_, text)
				make("TextLabel", { Size = UDim2.new(1, 0, 0, 24), BackgroundTransparency = 1, TextXAlignment = Enum.TextXAlignment.Left, Text = text, Font = Enum.Font.GothamMedium, TextSize = 12, TextColor3 = Color3.fromRGB(155, 175, 210), ZIndex = 25 }, page)
			end,
		}
	end
	function adapter:SetTabVisible(name, visible) local entry = self.tabs[name]; if entry then entry.visible = visible; entry.btn.Visible = visible end end
	function adapter:destroy() gui:Destroy() end
	return adapter
end

---------------------------------------------------------------- ESP

local espGui = make("ScreenGui", { Name = "ErrorServerESP", IgnoreGuiInset = true, ResetOnSpawn = false, ZIndexBehavior = Enum.ZIndexBehavior.Sibling, DisplayOrder = 50 }, player:WaitForChild("PlayerGui"))

local RIG_CONNECTIONS = {
	{"Head", "UpperTorso"}, {"UpperTorso", "LowerTorso"}, {"UpperTorso", "LeftUpperArm"},
	{"LeftUpperArm", "LeftLowerArm"}, {"LeftLowerArm", "LeftHand"}, {"UpperTorso", "RightUpperArm"},
	{"RightUpperArm", "RightLowerArm"}, {"RightLowerArm", "RightHand"}, {"LowerTorso", "LeftUpperLeg"},
	{"LeftUpperLeg", "LeftLowerLeg"}, {"LeftLowerLeg", "LeftFoot"}, {"LowerTorso", "RightUpperLeg"},
	{"RightUpperLeg", "RightLowerLeg"}, {"RightLowerLeg", "RightFoot"},
}
local R6_CONNECTIONS = { {"Head", "Torso"}, {"Torso", "Left Arm"}, {"Torso", "Right Arm"}, {"Torso", "Left Leg"}, {"Torso", "Right Leg"} }

local function createEsp()
	local box = make("Frame", { BackgroundTransparency = 1, Visible = false }, espGui)
	local fill = make("Frame", { Size = UDim2.fromScale(1, 1), BorderSizePixel = 0 }, box); corner(fill, UDim.new(0, 4))
	local healthBack = make("Frame", { Position = UDim2.fromOffset(-8, 0), Size = UDim2.new(0, 4, 1, 0), BackgroundColor3 = Color3.new(0, 0, 0), BackgroundTransparency = 0.4, BorderSizePixel = 0 }, box)
	local healthFill = make("Frame", { AnchorPoint = Vector2.new(0, 1), Position = UDim2.fromScale(0, 1), BorderSizePixel = 0 }, healthBack); corner(healthBack, UDim.new(1, 0)); corner(healthFill, UDim.new(1, 0))
	local label = make("TextLabel", { AnchorPoint = Vector2.new(0.5, 1), Position = UDim2.new(0.5, 0, 0, -5), Size = UDim2.fromOffset(0, 18), AutomaticSize = Enum.AutomaticSize.X, BackgroundColor3 = Color3.fromRGB(16, 20, 30), BackgroundTransparency = 0.25, Font = Enum.Font.GothamBold, TextSize = 12, TextColor3 = Color3.new(1, 1, 1) }, box); corner(label, UDim.new(1, 0))
	local dist = make("TextLabel", { AnchorPoint = Vector2.new(0.5, 0), Position = UDim2.new(0.5, 0, 1, 3), Size = UDim2.fromOffset(100, 14), BackgroundTransparency = 1, Font = Enum.Font.GothamMedium, TextSize = 11, TextColor3 = Color3.new(1, 1, 1) }, box)
	local skeleton = {}; for i = 1, 14 do skeleton[i] = make("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), BorderSizePixel = 0, Visible = false }, espGui) end
	local headOutline = make("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), BackgroundTransparency = 0.75, Visible = false }, espGui); corner(headOutline, UDim.new(1, 0))
	local tracer = make("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), BorderSizePixel = 0, Visible = false }, espGui)
	return { box = box, fill = fill, healthBack = healthBack, healthFill = healthFill, label = label, distance = dist, skeleton = skeleton, headOutline = headOutline, tracer = tracer }
end

local function drawLine(line, a, b, color)
	local d = b - a
	line.BackgroundColor3 = color
	line.Position = UDim2.fromOffset((a.X + b.X) / 2, (a.Y + b.Y) / 2)
	line.Size = UDim2.fromOffset(d.Magnitude, 2)
	line.Rotation = math.deg(math.atan2(d.Y, d.X))
	line.Visible = true
end

local function updateEsp(camera)
	local myChar = player.Character
	local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
	local myY = myRoot and myRoot.Position.Y or 0
	for _, other in Players:GetPlayers() do
		if other == player then continue end
		local esp = espList[other] or createEsp(); espList[other] = esp
		local char, root, head = getParts(other)
		local withinDist = (not myRoot or not root) or ((root.Position - myRoot.Position).Magnitude <= CONFIG.ESP.MaxDistance)
		local visible = CONFIG.ESP.Enabled and withinDist and char ~= nil and showOnEsp(other) and isAlive(other) and not isImmune(other) and not isSkyCorpse(root, myY)
		local center, onScreen
		if visible then center, onScreen = camera:WorldToViewportPoint(root.Position); visible = onScreen end
		esp.box.Visible = false; esp.headOutline.Visible = false; esp.tracer.Visible = false
		for _, line in esp.skeleton do line.Visible = false end
		if not visible then continue end

		local color = CONFIG.ESP.Color
		if CONFIG.ESP.WallCheck then
			local params = RaycastParams.new(); params.FilterType = Enum.RaycastFilterType.Exclude; params.FilterDescendantsInstances = { myChar, camera }
			local hit = workspace:Raycast(camera.CFrame.Position, head.Position - camera.CFrame.Position, params)
			color = (not hit or hit.Instance:IsDescendantOf(char)) and Color3.fromRGB(165, 240, 215) or CONFIG.ESP.Color
		end
		local top = camera:WorldToViewportPoint(root.Position + Vector3.new(0, 3, 0))
		local bottom = camera:WorldToViewportPoint(root.Position - Vector3.new(0, 3.5, 0))
		local h = math.abs(bottom.Y - top.Y)
		esp.box.Position = UDim2.fromOffset(center.X - h * 0.3, math.min(top.Y, bottom.Y)); esp.box.Size = UDim2.fromOffset(h * 0.6, h); esp.box.Visible = true
		esp.fill.Visible = CONFIG.ESP.Boxes; esp.fill.BackgroundColor3 = color; esp.fill.BackgroundTransparency = 0.82
		local hum = char:FindFirstChildOfClass("Humanoid"); local hp01 = math.clamp(hum.Health / math.max(hum.MaxHealth, 1), 0, 1)
		esp.healthBack.Visible = CONFIG.ESP.HealthBar; esp.healthFill.Size = UDim2.fromScale(1, hp01); esp.healthFill.BackgroundColor3 = Color3.fromRGB(255, 110, 140):Lerp(Color3.fromRGB(140, 245, 190), hp01)
		esp.label.Text = "  " .. other.DisplayName .. "  "; esp.label.Visible = CONFIG.ESP.Names
		esp.distance.Visible = CONFIG.ESP.Distance and myRoot ~= nil
		if myRoot then esp.distance.Text = math.floor((root.Position - myRoot.Position).Magnitude) .. " studs" end
		if CONFIG.ESP.HeadOutline then
			local hp, hos = camera:WorldToViewportPoint(head.Position)
			if hos then local r = math.clamp(h * 0.09, 4, 22); esp.headOutline.Position = UDim2.fromOffset(hp.X, hp.Y); esp.headOutline.Size = UDim2.fromOffset(r * 2, r * 2); esp.headOutline.BackgroundColor3 = color; esp.headOutline.Visible = true end
		end
		if CONFIG.ESP.Skeleton then
			local conns = char:FindFirstChild("UpperTorso") and RIG_CONNECTIONS or R6_CONNECTIONS
			for i, pair in conns do
				local pA, pB = char:FindFirstChild(pair[1]), char:FindFirstChild(pair[2])
				if pA and pB and esp.skeleton[i] then
					local p1, v1 = camera:WorldToViewportPoint(pA.Position); local p2, v2 = camera:WorldToViewportPoint(pB.Position)
					if v1 and v2 then drawLine(esp.skeleton[i], Vector2.new(p1.X, p1.Y), Vector2.new(p2.X, p2.Y), color) end
				end
			end
		end
		if CONFIG.ESP.Tracers then drawLine(esp.tracer, Vector2.new(camera.ViewportSize.X / 2, camera.ViewportSize.Y), Vector2.new(center.X, center.Y), color) end
	end
end

---------------------------------------------------------------- WEAPON MODS

restoreAllFireRates = function() for inst, orig in originalFireRates do if inst and inst.Parent then pcall(function() inst.Value = orig end) end end; table.clear(originalFireRates) end
local function patchFireRate(inst)
	if not inst then return end
	local mult = math.clamp(CONFIG.Aimbot.FireRate, 1, 10)
	for _, desc in inst:GetDescendants() do
		if desc:IsA("NumberValue") or desc:IsA("IntValue") then
			local n = desc.Name:lower()
			if n == "firerate" or n == "fire_rate" or n == "rate" or n == "delay" or n == "cooldown" or n == "firedelay" or n == "firetime" then
				if not originalFireRates[desc] then originalFireRates[desc] = desc.Value end
				desc.Value = math.max(0.01, originalFireRates[desc] / mult)
			end
		end
	end
end
applyFireRate = function()
	if not CONFIG.Aimbot.FireRateMod then restoreAllFireRates(); return end
	local char = player.Character
	if char then for _, child in char:GetChildren() do if child:IsA("Tool") then patchFireRate(child) end end end
	local weapons = ReplicatedStorage:FindFirstChild("Weapons")
	if weapons then for _, w in weapons:GetChildren() do patchFireRate(w) end end
end
restoreAllAmmo = function() for inst, orig in originalAmmoValues do if inst and inst.Parent then pcall(function() inst.Value = orig end) end end; table.clear(originalAmmoValues); table.clear(maxAmmoValues) end
local function patchAmmo(tool)
	if not tool then return end
	for _, desc in tool:GetDescendants() do
		if desc:IsA("NumberValue") or desc:IsA("IntValue") then
			local n = desc.Name:lower()
			if n:find("ammo") or n:find("mag") or n:find("clip") or n == "bullets" then
				if not originalAmmoValues[desc] then originalAmmoValues[desc] = desc.Value end
				desc.Value = math.max(desc.Value, 999)
			end
		end
	end
end
local function restoreAllDamage() for inst, orig in originalDamageValues do if inst and inst.Parent then pcall(function() inst.Value = orig end) end end; table.clear(originalDamageValues) end
patchMagicDamage = function(tool)
	if not tool then return end
	for _, desc in tool:GetDescendants() do
		if desc:IsA("NumberValue") or desc:IsA("IntValue") then
			if desc.Name:lower():find("damage") then
				if not originalDamageValues[desc] then originalDamageValues[desc] = desc.Value end
				desc.Value = math.max(originalDamageValues[desc], CONFIG.Aimbot.MagicDamage)
			end
		end
	end
end
local function fireMagicBullet()
	local char = player.Character; local tool = char and char:FindFirstChildOfClass("Tool"); local camera = workspace.CurrentCamera
	if not char or not tool or not camera then return end
	local enemy = (target and targetStillValid(target)) and target or findNearestEnemy()
	if not enemy then return end
	local aimPart = getAimPoint(enemy); if not aimPart then return end
	patchMagicDamage(tool)
	local camPos = camera.CFrame.Position; local delta = aimPart.Position - camPos
	if delta.Magnitude > 0.5 then camera.CFrame = CFrame.lookAt(camPos, aimPart.Position) end
	local fireRemote = (ReplicatedStorage:FindFirstChild("Weapons") and ReplicatedStorage.Weapons:FindFirstChild("Fire", true)) or tool:FindFirstChild("Fire", true) or tool:FindFirstChild("Shoot", true)
	if fireRemote and fireRemote:IsA("RemoteEvent") then pcall(function() fireRemote:FireServer(camPos, delta.Unit) end) end
	pcall(function() tool:Activate() end)
end
applyMagicBullet = function()
	if not CONFIG.Aimbot.MagicBullet then restoreAllDamage(); if magicFireConn then magicFireConn:Disconnect(); magicFireConn = nil end; return end
	local char = player.Character
	if char then for _, child in char:GetChildren() do if child:IsA("Tool") then patchMagicDamage(child) end end end
	if not magicFireConn then
		magicFireConn = UserInputService.InputBegan:Connect(function(input, processed)
			if not processed and input.UserInputType == Enum.UserInputType.MouseButton1 and CONFIG.Aimbot.MagicBullet then fireMagicBullet() end
		end)
	end
end
local function hookCharacter(char)
	char.ChildAdded:Connect(function(child)
		if child:IsA("Tool") then
			task.wait(0.05)
			if CONFIG.Aimbot.FireRateMod then patchFireRate(child) end
			if CONFIG.Aimbot.InfAmmo then patchAmmo(child) end
			if CONFIG.Aimbot.MagicBullet then patchMagicDamage(child) end
		end
	end)
end
if player.Character then hookCharacter(player.Character) end
characterHookConn = player.CharacterAdded:Connect(hookCharacter)

---------------------------------------------------------------- PRESETS & TABS

local ui = buildWindUIAdapter()
local codeInput = ""

local function refreshEspColor() CONFIG.ESP.Color = Color3.fromRGB(CONFIG.ESP.Red, CONFIG.ESP.Green, CONFIG.ESP.Blue) end

local function applyPreset(preset)
	if preset == "Legit" then
		CONFIG.Rage.Enabled = false
		CONFIG.Aimbot.Enabled = true; CONFIG.Aimbot.FOV = 120; CONFIG.Aimbot.Speed = 35; CONFIG.Aimbot.WallCheck = true; CONFIG.Aimbot.TargetPart = "Head"
		CONFIG.Move.Walk = false; CONFIG.Move.Fly = false; CONFIG.Move.Noclip = false; CONFIG.Move.Spin = false
	elseif preset == "Rage" then
		CONFIG.Rage.Enabled = true; CONFIG.Rage.FollowDistance = 2.5; CONFIG.Rage.SnapCamera = true
		CONFIG.Aimbot.Enabled = true; CONFIG.Aimbot.FOV = 360; CONFIG.Aimbot.Speed = 100; CONFIG.Aimbot.WallCheck = false; CONFIG.Aimbot.AutoFire = true
	elseif preset == "Movement" then
		CONFIG.Rage.Enabled = false
		CONFIG.Move.Walk = true; CONFIG.Move.WalkSpeed = 64; CONFIG.Move.Fly = true; CONFIG.Move.FlySpeed = 90; CONFIG.Move.Noclip = true
	end
	ui.notify(HUB_META.Name, "Preset applied: " .. preset)
end

local espTab = ui:CreateTab("ESP", "lucide:eye")
espTab:Toggle("ESP Enabled", CONFIG.ESP.Enabled, function(v) CONFIG.ESP.Enabled = v end)
espTab:Toggle("Ignore Friends", CONFIG.Filters.IgnoreFriends, function(v) CONFIG.Filters.IgnoreFriends = v end)
espTab:Toggle("Boxes", CONFIG.ESP.Boxes, function(v) CONFIG.ESP.Boxes = v end)
espTab:Toggle("Names", CONFIG.ESP.Names, function(v) CONFIG.ESP.Names = v end)
espTab:Toggle("Skeleton", CONFIG.ESP.Skeleton, function(v) CONFIG.ESP.Skeleton = v end)
espTab:Toggle("Head Outline", CONFIG.ESP.HeadOutline, function(v) CONFIG.ESP.HeadOutline = v end)
espTab:Toggle("Tracers", CONFIG.ESP.Tracers, function(v) CONFIG.ESP.Tracers = v end)
espTab:Toggle("Team Check", CONFIG.ESP.TeamCheck, function(v) CONFIG.ESP.TeamCheck = v end)
espTab:Toggle("Wall Check", CONFIG.ESP.WallCheck, function(v) CONFIG.ESP.WallCheck = v end)
espTab:Toggle("Health Bar", CONFIG.ESP.HealthBar, function(v) CONFIG.ESP.HealthBar = v end)
espTab:Toggle("Distance", CONFIG.ESP.Distance, function(v) CONFIG.ESP.Distance = v end)
espTab:Slider("ESP Distance", 50, 1500, CONFIG.ESP.MaxDistance, function(v) CONFIG.ESP.MaxDistance = v end)
espTab:Slider("ESP Red", 0, 255, CONFIG.ESP.Red, function(v) CONFIG.ESP.Red = v; refreshEspColor() end)
espTab:Slider("ESP Green", 0, 255, CONFIG.ESP.Green, function(v) CONFIG.ESP.Green = v; refreshEspColor() end)
espTab:Slider("ESP Blue", 0, 255, CONFIG.ESP.Blue, function(v) CONFIG.ESP.Blue = v; refreshEspColor() end)
espTab:Slider("Refresh Hz", 30, 240, CONFIG.ESP.RefreshRate, function(v) CONFIG.ESP.RefreshRate = v end)

local aimTab = ui:CreateTab("Aimbot", "lucide:crosshair")
aimTab:Toggle("Aimbot Enabled", CONFIG.Aimbot.Enabled, function(v) CONFIG.Aimbot.Enabled = v end)
aimTab:Toggle("FOV Circle", CONFIG.UI.ShowFovCircle, function(v) CONFIG.UI.ShowFovCircle = v end)
aimTab:Toggle("Ignore Friends", CONFIG.Filters.IgnoreFriends, function(v) CONFIG.Filters.IgnoreFriends = v end)
aimTab:Toggle("Team Check", CONFIG.Aimbot.TeamCheck, function(v) CONFIG.Aimbot.TeamCheck = v end)
aimTab:Toggle("Wall Check", CONFIG.Aimbot.WallCheck, function(v) CONFIG.Aimbot.WallCheck = v end)
aimTab:Toggle("Alive Check", CONFIG.Aimbot.AliveCheck, function(v) CONFIG.Aimbot.AliveCheck = v end)
aimTab:Button("Target Part: Head / Root", function()
	CONFIG.Aimbot.TargetPart = (CONFIG.Aimbot.TargetPart == "Head") and "HumanoidRootPart" or "Head"
	ui.notify(HUB_META.Name, "Target: " .. CONFIG.Aimbot.TargetPart)
end)
aimTab:Slider("Aim Distance", 50, 1000, CONFIG.Aimbot.MaxDistance, function(v) CONFIG.Aimbot.MaxDistance = v end)
aimTab:Toggle("FireRate Mod", CONFIG.Aimbot.FireRateMod, function(v) CONFIG.Aimbot.FireRateMod = v; applyFireRate() end)
aimTab:Slider("FireRate x", 1, 10, CONFIG.Aimbot.FireRate, function(v) CONFIG.Aimbot.FireRate = v; if CONFIG.Aimbot.FireRateMod then restoreAllFireRates(); applyFireRate() end end)
aimTab:Toggle("Auto Fire", CONFIG.Aimbot.AutoFire, function(v) CONFIG.Aimbot.AutoFire = v end)
aimTab:Toggle("Inf Ammo", CONFIG.Aimbot.InfAmmo, function(v) CONFIG.Aimbot.InfAmmo = v; if not v then restoreAllAmmo() end end)
aimTab:Toggle("Magic Bullet", CONFIG.Aimbot.MagicBullet, function(v) CONFIG.Aimbot.MagicBullet = v; applyMagicBullet() end)
aimTab:Slider("Magic Dmg", 10, 500, CONFIG.Aimbot.MagicDamage, function(v) CONFIG.Aimbot.MagicDamage = v end)
aimTab:Slider("FOV", 30, 500, CONFIG.Aimbot.FOV, function(v) CONFIG.Aimbot.FOV = v end)
aimTab:Slider("Snap Speed", 5, 100, CONFIG.Aimbot.Speed, function(v) CONFIG.Aimbot.Speed = v end)
aimTab:Keybind("Aim Key", CONFIG.Aimbot.AimKey, function(keyName) CONFIG.Aimbot.AimKey = keyName end)

local moveTab = ui:CreateTab("Movement", "lucide:zap")
moveTab:Toggle("WalkSpeed", CONFIG.Move.Walk, function(v) CONFIG.Move.Walk = v end)
moveTab:Slider("Walk Speed", 16, 200, CONFIG.Move.WalkSpeed, function(v) CONFIG.Move.WalkSpeed = v end)
moveTab:Toggle("Fly", CONFIG.Move.Fly, function(v) CONFIG.Move.Fly = v end)
moveTab:Slider("Fly Speed", 10, 200, CONFIG.Move.FlySpeed, function(v) CONFIG.Move.FlySpeed = v end)
moveTab:Toggle("Noclip", CONFIG.Move.Noclip, function(v) CONFIG.Move.Noclip = v end)
moveTab:Toggle("Spinbot", CONFIG.Move.Spin, function(v) CONFIG.Move.Spin = v end)

local rageTab = ui:CreateTab("Rage", "lucide:flame")
rageTab:Toggle("Ragebot", CONFIG.Rage.Enabled, function(v) CONFIG.Rage.Enabled = v end)
rageTab:Slider("Follow Dist", 1, 10, CONFIG.Rage.FollowDistance, function(v) CONFIG.Rage.FollowDistance = v end)
rageTab:Slider("Height Offset", -4, 4, CONFIG.Rage.HeightOffset, function(v) CONFIG.Rage.HeightOffset = v end)

local settingsTab = ui:CreateTab("Settings", "lucide:settings")
settingsTab:Label("UI Mode: " .. ui.mode .. " • Dev: " .. HUB_META.Developer)
settingsTab:Button("Preset: Legit", function() applyPreset("Legit") end)
settingsTab:Button("Preset: Rage", function() applyPreset("Rage") end)
settingsTab:Button("Preset: Movement", function() applyPreset("Movement") end)
settingsTab:Button("Theme: Dark / Light", function()
	local nextTheme = (CONFIG.UI.Theme == "Dark") and "Light" or "Dark"
	ui.setTheme(nextTheme)
	ui.notify(HUB_META.Name, "Theme: " .. nextTheme)
end)
settingsTab:Input("Config Code", "ABCDE", function(txt)
	codeInput = string.sub(string.gsub(txt or "", "[^A-Za-z]", ""), 1, 5):upper()
end)
settingsTab:Button("Save Config", function()
	local code = ""; for _ = 1, 5 do code ..= string.char(math.random(65, 90)) end
	local snapshot = { Filters = table.clone(CONFIG.Filters) }
	for _, k in { "ESP", "Aimbot", "Rage", "Move" } do snapshot[k] = table.clone(CONFIG[k]) end
	local encoded = HttpService:JSONEncode(snapshot)
	savedConfigs[code] = encoded
	codeInput = code
	local copied = setClipboardSafe(encoded)
	ui.notify(HUB_META.Name, "Saved " .. code .. (copied and " (JSON copied)" or ""))
end)
settingsTab:Button("Load Config", function()
	local raw = string.match(codeInput or "", "^%s*(.-)%s*$")
	local json = savedConfigs[string.upper(raw)] or (string.sub(raw, 1, 1) == "{" and raw or nil)
	if not json then ui.notify(HUB_META.Name, "Code or JSON not found"); return end
	local ok, decoded = pcall(function() return HttpService:JSONDecode(json) end)
	if not ok or type(decoded) ~= "table" then ui.notify(HUB_META.Name, "Invalid config JSON"); return end
	for sec, tbl in decoded do
		if type(CONFIG[sec]) == "table" and type(tbl) == "table" then
			for k, v in tbl do if type(CONFIG[sec][k]) == type(v) then CONFIG[sec][k] = v end end
		end
	end
	refreshEspColor(); applyFireRate(); applyMagicBullet()
	ui.notify(HUB_META.Name, "Config loaded")
end)
settingsTab:Button("Unload Hub", function() unloadHub() end)

---------------------------------------------------------------- LOOPS & UNLOAD

local fovCircle = make("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), BackgroundTransparency = 1, Visible = false }, espGui)
corner(fovCircle, UDim.new(1, 0)); make("UIStroke", { Color = Color3.fromRGB(95, 165, 255), Thickness = 1.5 }, fovCircle)

local targetBadge = make("TextLabel", {
	AnchorPoint = Vector2.new(0.5, 0), Position = UDim2.new(0.5, 0, 0.5, 10),
	Size = UDim2.fromOffset(220, 22), BackgroundColor3 = Color3.fromRGB(12, 16, 24),
	BackgroundTransparency = 0.25, Text = "", Font = Enum.Font.GothamBold, TextSize = 11,
	TextColor3 = Color3.fromRGB(165, 240, 215), Visible = false,
}, espGui)
corner(targetBadge, UDim.new(1, 0))

local nextEsp = 0
local targetLostAt, aimCooldownUntil, lastTargetPos = 0, 0, nil

local function angleDiff(a, b)
	local d = (b - a) % (math.pi * 2)
	if d > math.pi then d -= math.pi * 2 end
	return d
end

RunService:BindToRenderStep("ErrorServerEspAim", Enum.RenderPriority.Camera.Value + 1, function()
	local camera = workspace.CurrentCamera
	if not camera then return end
	fovCircle.Visible = CONFIG.UI.ShowFovCircle and CONFIG.Aimbot.Enabled
	fovCircle.Size = UDim2.fromOffset(CONFIG.Aimbot.FOV * 2, CONFIG.Aimbot.FOV * 2)

	local aiming = CONFIG.Aimbot.Enabled and not CONFIG.Rage.Enabled and isAimHeld()
	if aiming and os.clock() >= aimCooldownUntil then
		if target and not targetStillValid(target) then
			immuneUntil[target] = os.clock() + CONFIG.Aimbot.KillImmunityTime
			target = nil; targetLostAt = os.clock(); aimCooldownUntil = os.clock() + CONFIG.Aimbot.KillDelay
		end
		if not target and (os.clock() - targetLostAt) >= CONFIG.Aimbot.ReacquireDelay then
			target = findTarget(camera, CONFIG.Aimbot.FOV)
		end
		if target then
			local aimPart = getAimPoint(target)
			local _, root = getParts(target)
			if aimPart and root then
				if lastTargetPos and (root.Position - lastTargetPos).Magnitude > CONFIG.Aimbot.TeleportJump then
					target = nil; lastTargetPos = nil
				else
					lastTargetPos = root.Position
					local camPos = camera.CFrame.Position
					local delta = aimPart.Position - camPos
					if delta.Magnitude > 0.25 then
						local goalLook = delta.Unit
						local goalYaw = math.atan2(-goalLook.X, -goalLook.Z)
						local goalPitch = math.clamp(math.asin(math.clamp(goalLook.Y, -1, 1)), -math.rad(CONFIG.Aimbot.MaxPitch), math.rad(CONFIG.Aimbot.MaxPitch))

						local _, curYaw, _ = camera.CFrame:ToEulerAnglesYXZ()
						local curPitch = math.asin(math.clamp(camera.CFrame.LookVector.Y, -1, 1))
						local alpha = math.clamp(CONFIG.Aimbot.Speed / 100, 0.05, 1)
						local nextYaw = curYaw + angleDiff(curYaw, goalYaw) * alpha
						local nextPitch = curPitch + (goalPitch - curPitch) * alpha

						camera.CFrame = CFrame.new(camPos) * CFrame.fromEulerAnglesYXZ(nextPitch, nextYaw, 0)
						targetBadge.Text = "LOCK: " .. target.DisplayName .. " (" .. CONFIG.Aimbot.TargetPart .. ")"
						targetBadge.Visible = true
					end
				end
			end
		else
			targetBadge.Visible = false
		end
	else
		target = nil; lastTargetPos = nil
		targetBadge.Visible = false
	end

	local now = os.clock()
	if now >= nextEsp then
		nextEsp = math.max(nextEsp + 1 / CONFIG.ESP.RefreshRate, now)
		updateEsp(camera)
	end
end)

local normalSpeed, flyMount, spinning, noclipped = nil, nil, false, {}
local function axis(pos, neg) return (UserInputService:IsKeyDown(pos) and 1 or 0) - (UserInputService:IsKeyDown(neg) and 1 or 0) end

table.insert(connections, RunService.Heartbeat:Connect(function(dt)
	local char = player.Character; local hum = char and char:FindFirstChildOfClass("Humanoid"); local root = char and char:FindFirstChild("HumanoidRootPart")
	if hum and root then
		if CONFIG.Move.Walk then normalSpeed = normalSpeed or 16; hum.WalkSpeed = CONFIG.Move.WalkSpeed
		elseif normalSpeed then hum.WalkSpeed = normalSpeed; normalSpeed = nil end
		if CONFIG.Move.Fly then
			if not flyMount or flyMount.Parent ~= root then flyMount = make("Attachment", {}, root); make("LinearVelocity", { Name = "Force", Attachment0 = flyMount, MaxForce = math.huge }, flyMount) end
			local dir = Vector3.zero
			if not UserInputService:GetFocusedTextBox() then
				local look = workspace.CurrentCamera.CFrame
				dir = look.LookVector * axis(Enum.KeyCode.W, Enum.KeyCode.S) + look.RightVector * axis(Enum.KeyCode.D, Enum.KeyCode.A) + Vector3.yAxis * axis(Enum.KeyCode.Space, Enum.KeyCode.LeftControl)
			end
			flyMount.Force.VectorVelocity = dir.Magnitude > 0 and dir.Unit * CONFIG.Move.FlySpeed or Vector3.zero
		elseif flyMount then flyMount:Destroy(); flyMount = nil end
		if CONFIG.Move.Spin and not target then spinning = true; hum.AutoRotate = false; root.CFrame *= CFrame.Angles(0, math.rad(1000) * dt, 0)
		elseif spinning then spinning = false; hum.AutoRotate = true end
	end

	if CONFIG.Rage.Enabled then
		local camera = workspace.CurrentCamera
		if camera and hum and root then
			if not rageTarget or not targetStillValid(rageTarget) then if os.clock() >= rageSwitchAt then rageTarget = findRageTarget(camera, nil) end end
			if rageTarget then
				local _, rRoot, rHead = getParts(rageTarget)
				if rRoot and rHead then
					if CONFIG.Rage.ForcePhysics and savedAutoRotate == nil then savedAutoRotate = hum.AutoRotate; hum.AutoRotate = false end
					wasRageActive = true
					local backPos = (rRoot.CFrame * CFrame.new(0, CONFIG.Rage.HeightOffset, CONFIG.Rage.FollowDistance)).Position
					root.CFrame = CFrame.new(backPos, rRoot.Position + Vector3.new(0, CONFIG.Rage.HeightOffset, 0))
					root.AssemblyLinearVelocity = Vector3.zero
					if CONFIG.Rage.SnapCamera then camera.CFrame = CFrame.lookAt(camera.CFrame.Position, rHead.Position) end
				end
			end
		end
	elseif wasRageActive then
		wasRageActive = false; rageTarget = nil
		if savedAutoRotate ~= nil and hum then hum.AutoRotate = savedAutoRotate; savedAutoRotate = nil end
	end

	if CONFIG.Aimbot.AutoFire and UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton1) then
		local tool = char and char:FindFirstChildOfClass("Tool")
		if tool and (os.clock() - lastAutoFire) >= 1 / math.max(1, CONFIG.Aimbot.FireRate * 15) then lastAutoFire = os.clock(); pcall(function() tool:Activate() end) end
	end
	if CONFIG.Aimbot.InfAmmo and char then local tool = char:FindFirstChildOfClass("Tool"); if tool then patchAmmo(tool) end end
	if CONFIG.EnforceServerGates and player:GetAttribute("HacksReady") then
		for tabName in ui.tabs do ui:SetTabVisible(tabName, player:GetAttribute("Hack_" .. tabName) == true) end
	end
end))

table.insert(connections, RunService.Stepped:Connect(function()
	local char = player.Character
	if CONFIG.Move.Noclip and char then
		for _, p in char:GetDescendants() do if p:IsA("BasePart") and p.CanCollide then p.CanCollide = false; noclipped[p] = true end end
	elseif next(noclipped) then
		for p in noclipped do p.CanCollide = true end; table.clear(noclipped)
	end
end))

local menuState = CONFIG.UI.OpenOnStart
table.insert(connections, UserInputService.InputBegan:Connect(function(input, typing)
	if not typing and input.KeyCode == HUB_META.ToggleKey then menuState = not menuState; ui.setVisible(menuState) end
end))

unloadHub = function()
	restoreAllFireRates(); restoreAllAmmo(); restoreAllDamage()
	if magicFireConn then magicFireConn:Disconnect() end
	if characterHookConn then characterHookConn:Disconnect() end
	RunService:UnbindFromRenderStep("ErrorServerEspAim")
	for _, c in connections do c:Disconnect() end
	for _, esp in espList do esp.box:Destroy(); esp.headOutline:Destroy(); esp.tracer:Destroy() end
	table.clear(espList); espGui:Destroy(); ui:destroy(); env.__errorserver_hub = nil
end

ui.notify(HUB_META.Name, "Loaded (" .. ui.mode .. ") by " .. HUB_META.Developer)
