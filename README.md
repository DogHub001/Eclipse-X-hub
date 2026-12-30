print("[EclipseXHub] Iniciando...")

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local VirtualInputManager = nil
pcall(function()
    VirtualInputManager = game:GetService("VirtualInputManager")
end)

local LocalPlayer = Players.LocalPlayer
if not LocalPlayer then
    Players:GetPropertyChangedSignal("LocalPlayer"):Wait()
    LocalPlayer = Players.LocalPlayer
end

local function GetGuiParent()
    local pg = LocalPlayer:FindFirstChildOfClass("PlayerGui")
    if pg then return pg end
    local ok, waited = pcall(function()
        return LocalPlayer:WaitForChild("PlayerGui", 5)
    end)
    if ok and waited then return waited end
    if typeof(gethui) == "function" then
        local okGH, ui = pcall(gethui)
        if okGH and ui then return ui end
    end
    local okCG, cg = pcall(function()
        return game:GetService("CoreGui")
    end)
    if okCG and cg then return cg end
    return nil
end

local GuiParent = GetGuiParent()
if not GuiParent then
    warn("[EclipseXHub] Sem container de GUI disponivel.")
    return
end

pcall(function()
    for _, name in ipairs({ "EclipseXHub_MainGui", "EclipseXHub_ToggleGui", "EclipseXHub_EspGui", "EclipseXHub_FixedClickGui" }) do
        local old = GuiParent:FindFirstChild(name)
        if old then old:Destroy() end
    end
    local oldWater = Workspace:FindFirstChild("EclipseXHub_WaterWalkPart")
    if oldWater then oldWater:Destroy() end
end)

local Env = (typeof(getgenv) == "function" and getgenv()) or _G
if type(Env.EclipseXHubConfig) ~= "table" then
    Env.EclipseXHubConfig = {}
end
local Cfg = Env.EclipseXHubConfig

-- Fast Attack ja vem ativado por padrao
if Cfg.PacketFastAttack == nil then Cfg.PacketFastAttack = true end
if Cfg.SupremeAttack == nil then Cfg.SupremeAttack = false end
Cfg.PacketBurstCount = math.clamp(math.floor(tonumber(Cfg.PacketBurstCount) or 5), 1, 15)
Cfg.PacketInterval = math.clamp(tonumber(Cfg.PacketInterval) or 0.05, 0.02, 1.0)
Cfg.MultiTargetRadius = math.clamp(tonumber(Cfg.MultiTargetRadius) or 180, 20, 1500)
Cfg.SupremeRange = math.clamp(tonumber(Cfg.SupremeRange) or 350, 30, 1500)

if Cfg.FarmFlightEnabled == nil then Cfg.FarmFlightEnabled = true end
Cfg.FarmFlightSpeed = math.clamp(tonumber(Cfg.FarmFlightSpeed) or 50, 1, 200)

if Cfg.WaterWalk == nil then Cfg.WaterWalk = false end
if Cfg.FarmNearby == nil then Cfg.FarmNearby = false end
Cfg.NearbyRadius = math.clamp(tonumber(Cfg.NearbyRadius) or 220, 20, 1500)

if Cfg.AutoFarmLevel == nil then Cfg.AutoFarmLevel = false end
if Cfg.AutoQuest == nil then Cfg.AutoQuest = false end
if Cfg.QuestLoopCycle == nil then Cfg.QuestLoopCycle = true end

if Cfg.AutoCollectFruit == nil then Cfg.AutoCollectFruit = false end
if Cfg.EspFruit == nil then Cfg.EspFruit = false end

if Cfg.AutoEquip == nil then Cfg.AutoEquip = true end
Cfg.SelectWeapon = tostring(Cfg.SelectWeapon or "")

if Cfg.ChristmasFarm == nil then Cfg.ChristmasFarm = false end
if Cfg.ChristmasCollect == nil then Cfg.ChristmasCollect = true end
if Cfg.ChristmasFixedClick == nil then Cfg.ChristmasFixedClick = true end
Cfg.ChristmasFilter = tostring(Cfg.ChristmasFilter or "")

if Cfg.EspPlayers == nil then Cfg.EspPlayers = false end
if Cfg.EspNpcs == nil then Cfg.EspNpcs = false end
if Cfg.EspShowDistance == nil then Cfg.EspShowDistance = true end
Cfg.EspMaxDistance = math.clamp(tonumber(Cfg.EspMaxDistance) or 1500, 100, 5000)

local Colors = {
    BgMain = Color3.fromRGB(12, 14, 22),
    BgSide = Color3.fromRGB(17, 20, 31),
    BgCard = Color3.fromRGB(24, 28, 42),
    BgInput = Color3.fromRGB(10, 12, 18),
    Accent = Color3.fromRGB(124, 92, 255),
    AccentSoft = Color3.fromRGB(48, 35, 98),
    AccentBright = Color3.fromRGB(190, 172, 255),
    Cyan = Color3.fromRGB(64, 212, 255),
    TextMain = Color3.fromRGB(248, 250, 255),
    TextSub = Color3.fromRGB(148, 158, 184),
    Border = Color3.fromRGB(44, 52, 74),
    Ok = Color3.fromRGB(45, 212, 150),
    Warn = Color3.fromRGB(251, 191, 36),
    EnemyEsp = Color3.fromRGB(255, 92, 122),
    PlayerEsp = Color3.fromRGB(96, 215, 255),
    FruitEsp = Color3.fromRGB(255, 198, 70)
}

local StatusMessage = "Pronto"
local NearbyNpcCount = 0
local FarmFlightGoal = nil
local FlightVel = nil
local FlightGyro = nil
local HadQuestBefore = false
local FixedClickPos = Vector2.new(640, 420)

local UISync = {
    SetQuestState = nil,
    SetFarmState = nil,
    SetFlightSpeedValue = nil
}

local function GetChar()
    return LocalPlayer and LocalPlayer.Character
end

local function GetHum()
    local c = GetChar()
    return c and c:FindFirstChildOfClass("Humanoid")
end

local function GetRoot()
    local c = GetChar()
    return c and c:FindFirstChild("HumanoidRootPart")
end

local function GetLevel()
    local lvl = 1
    pcall(function()
        if not LocalPlayer then return end
        local data = LocalPlayer:FindFirstChild("Data")
        if data then
            local l = data:FindFirstChild("Level") or data:FindFirstChild("Lvl")
            if l and tonumber(l.Value) then
                lvl = tonumber(l.Value)
                return
            end
        end
        local ls = LocalPlayer:FindFirstChild("leaderstats")
        if ls then
            for _, v in ipairs(ls:GetChildren()) do
                local low = string.lower(v.Name)
                if (string.find(low, "level") or string.find(low, "lvl")) and v:IsA("ValueBase") and tonumber(v.Value) then
                    lvl = tonumber(v.Value)
                    return
                end
            end
        end
        local attr = LocalPlayer:GetAttribute("Level") or LocalPlayer:GetAttribute("Lvl")
        if tonumber(attr) then
            lvl = tonumber(attr)
        end
    end)
    return lvl or 1
end

local function GetPingMs()
    local ping = 0
    pcall(function()
        local stats = game:FindService("Stats")
        local netItem = stats and stats.Network and stats.Network:FindFirstChild("ServerStatsItem")
        local dataPing = netItem and netItem:FindFirstChild("Data Ping")
        if dataPing and type(dataPing.GetValue) == "function" then
            ping = tonumber(dataPing:GetValue()) or 0
        end
    end)
    return math.floor(ping + 0.5)
end

local CurrentFps = 60
pcall(function()
    local frames = 0
    local elapsed = 0
    RunService.RenderStepped:Connect(function(dt)
        frames += 1
        elapsed += (dt or 0)
        if elapsed >= 0.5 then
            CurrentFps = math.clamp(math.floor((frames / elapsed) + 0.5), 1, 999)
            frames = 0
            elapsed = 0
        end
    end)
end)

local function FormatDuration(sec)
    local total = math.max(0, math.floor(tonumber(sec) or 0))
    local h = math.floor(total / 3600)
    local m = math.floor((total % 3600) / 60)
    local s = total % 60
    return string.format("%02d:%02d:%02d", h, m, s)
end

local XmasCycleSeconds = 3600
local function GetChristmasLiveTimerText()
    local now = 0
    pcall(function() now = os.time() end)
    if not now or now <= 0 then
        now = math.floor(Workspace.DistributedGameTime)
    end
    local rem = XmasCycleSeconds - (now % XmasCycleSeconds)
    local clockStr = "00:00:00"
    pcall(function()
        clockStr = os.date("%H:%M:%S", now)
    end)
    return "Prox. Ciclo: " .. FormatDuration(rem) .. " | Hora: " .. tostring(clockStr)
end

local function DestroyFlightMovers()
    pcall(function()
        if FlightVel then FlightVel:Destroy() FlightVel = nil end
        if FlightGyro then FlightGyro:Destroy() FlightGyro = nil end
    end)
end

local function ClearFarmFlightGoal()
    FarmFlightGoal = nil
    DestroyFlightMovers()
    pcall(function()
        local hum = GetHum()
        if hum and hum.PlatformStand then
            hum.PlatformStand = false
        end
    end)
end

local function SetFarmFlightGoal(cf)
    if not cf then return end
    FarmFlightGoal = cf
end

local function SyncQuestAndFarmUI(questOn, farmOn)
    Cfg.AutoQuest = questOn == true
    Cfg.AutoFarmLevel = farmOn == true
    if UISync.SetQuestState then pcall(UISync.SetQuestState, Cfg.AutoQuest) end
    if UISync.SetFarmState then pcall(UISync.SetFarmState, Cfg.AutoFarmLevel) end
end

local function SetQuestMode(enabled)
    if enabled == true then
        HadQuestBefore = false
        SyncQuestAndFarmUI(true, false)
    else
        SyncQuestAndFarmUI(false, Cfg.AutoFarmLevel)
        if not Cfg.AutoFarmLevel and not Cfg.FarmNearby and not Cfg.ChristmasFarm and not Cfg.AutoCollectFruit then
            ClearFarmFlightGoal()
        end
    end
end

local function SetFarmLevelMode(enabled)
    if enabled == true then
        SyncQuestAndFarmUI(false, true)
    else
        SyncQuestAndFarmUI(Cfg.AutoQuest, false)
        if not Cfg.AutoQuest and not Cfg.FarmNearby and not Cfg.ChristmasFarm and not Cfg.AutoCollectFruit then
            ClearFarmFlightGoal()
        end
    end
end

local function InvokeComm(...)
    local args = { ... }
    pcall(function()
        local remotes = ReplicatedStorage:FindFirstChild("Remotes")
        local comm = remotes and remotes:FindFirstChild("CommF_")
        if comm and comm:IsA("RemoteFunction") then
            comm:InvokeServer(table.unpack(args))
        end
    end)
end

local function EquipWeapon()
    if not Cfg.AutoEquip then return nil end
    local char = GetChar()
    local hum = GetHum()
    if not char or not hum or hum.Health <= 0 then return nil end

    local equipped = char:FindFirstChildOfClass("Tool")
    if equipped then return equipped end

    local bp = LocalPlayer and LocalPlayer:FindFirstChild("Backpack")
    if not bp then return nil end

    if Cfg.SelectWeapon ~= "" then
        local chosen = bp:FindFirstChild(Cfg.SelectWeapon)
        if chosen and chosen:IsA("Tool") then
            pcall(function() hum:EquipTool(chosen) end)
            return chosen
        end
    end

    for _, t in ipairs(bp:GetChildren()) do
        if t:IsA("Tool") then
            pcall(function() hum:EquipTool(t) end)
            return t
        end
    end
    return nil
end

-- ========================================================
-- INTERFACE GRAFICA PRINCIPAL REFINADA
-- ========================================================
local MainGui = Instance.new("ScreenGui")
MainGui.Name = "EclipseXHub_MainGui"
MainGui.ResetOnSpawn = false
MainGui.IgnoreGuiInset = true
MainGui.DisplayOrder = 5000
MainGui.Parent = GuiParent

local WinW, WinH = 610, 356
local SideW = 158
local RightW = WinW - SideW - 20
local PageW = RightW - 6
local PageH = WinH - 68

local Window = Instance.new("Frame")
Window.Parent = MainGui
Window.Size = UDim2.new(0, WinW, 0, WinH)
Window.Position = UDim2.new(0.5, -WinW / 2, 0.5, -WinH / 2)
Window.BackgroundColor3 = Colors.BgMain
Window.Active = true
Window.Draggable = true
Instance.new("UICorner", Window).CornerRadius = UDim.new(0, 14)

local winStroke = Instance.new("UIStroke")
winStroke.Parent = Window
winStroke.Color = Colors.Border
winStroke.Thickness = 1.4

local winGrad = Instance.new("UIGradient")
winGrad.Parent = Window
winGrad.Rotation = 135
winGrad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(24, 27, 42)),
    ColorSequenceKeypoint.new(0.55, Color3.fromRGB(12, 14, 22)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(22, 16, 40))
})

local Sidebar = Instance.new("Frame")
Sidebar.Parent = Window
Sidebar.Size = UDim2.new(0, SideW, 1, -12)
Sidebar.Position = UDim2.new(0, 6, 0, 6)
Sidebar.BackgroundColor3 = Colors.BgSide
Instance.new("UICorner", Sidebar).CornerRadius = UDim.new(0, 12)

local sideStroke = Instance.new("UIStroke")
sideStroke.Parent = Sidebar
sideStroke.Color = Colors.Border
sideStroke.Thickness = 1

local BrandCard = Instance.new("Frame")
BrandCard.Parent = Sidebar
BrandCard.Size = UDim2.new(1, -14, 0, 44)
BrandCard.Position = UDim2.new(0, 7, 0, 7)
BrandCard.BackgroundColor3 = Colors.BgCard
Instance.new("UICorner", BrandCard).CornerRadius = UDim.new(0, 10)

local brandStroke = Instance.new("UIStroke")
brandStroke.Parent = BrandCard
brandStroke.Color = Colors.Border
brandStroke.Thickness = 1

local brandAccent = Instance.new("Frame")
brandAccent.Parent = BrandCard
brandAccent.Size = UDim2.new(0, 4, 0.65, 0)
brandAccent.Position = UDim2.new(0, 7, 0.175, 0)
brandAccent.BackgroundColor3 = Colors.Cyan
brandAccent.BorderSizePixel = 0
Instance.new("UICorner", brandAccent).CornerRadius = UDim.new(1, 0)

local BrandLbl = Instance.new("TextLabel")
BrandLbl.Parent = BrandCard
BrandLbl.Size = UDim2.new(1, -20, 1, 0)
BrandLbl.Position = UDim2.new(0, 17, 0, 0)
BrandLbl.BackgroundTransparency = 1
BrandLbl.Text = "ECLIPSE X HUB"
BrandLbl.TextColor3 = Colors.TextMain
BrandLbl.TextSize = 12
BrandLbl.Font = Enum.Font.GothamBold
BrandLbl.TextXAlignment = Enum.TextXAlignment.Left

local TabHolder = Instance.new("ScrollingFrame")
TabHolder.Parent = Sidebar
TabHolder.Size = UDim2.new(1, -10, 1, -104)
TabHolder.Position = UDim2.new(0, 5, 0, 57)
TabHolder.BackgroundTransparency = 1
TabHolder.ScrollBarThickness = 2
TabHolder.ScrollBarImageColor3 = Colors.Accent
TabHolder.BorderSizePixel = 0
TabHolder.AutomaticCanvasSize = Enum.AutomaticSize.Y
TabHolder.CanvasSize = UDim2.new(0, 0, 0, 0)

local TabLayout = Instance.new("UIListLayout")
TabLayout.Parent = TabHolder
TabLayout.Padding = UDim.new(0, 6)

local InfoLbl = Instance.new("TextLabel")
InfoLbl.Parent = Sidebar
InfoLbl.Size = UDim2.new(1, -14, 0, 36)
InfoLbl.Position = UDim2.new(0, 7, 1, -43)
InfoLbl.BackgroundColor3 = Colors.BgCard
InfoLbl.Text = "Lv. 1"
InfoLbl.TextColor3 = Colors.Ok
InfoLbl.TextSize = 11
InfoLbl.Font = Enum.Font.GothamBold
Instance.new("UICorner", InfoLbl).CornerRadius = UDim.new(0, 9)

local infoStroke = Instance.new("UIStroke")
infoStroke.Parent = InfoLbl
infoStroke.Color = Colors.Border
infoStroke.Thickness = 1

local Header = Instance.new("Frame")
Header.Parent = Window
Header.Size = UDim2.new(0, RightW, 0, 46)
Header.Position = UDim2.new(0, SideW + 12, 0, 6)
Header.BackgroundColor3 = Colors.BgCard
Instance.new("UICorner", Header).CornerRadius = UDim.new(0, 10)

local headerStroke = Instance.new("UIStroke")
headerStroke.Parent = Header
headerStroke.Color = Colors.Border
headerStroke.Thickness = 1

local HeaderTitle = Instance.new("TextLabel")
HeaderTitle.Parent = Header
HeaderTitle.Size = UDim2.new(0, 220, 0, 18)
HeaderTitle.Position = UDim2.new(0, 12, 0, 6)
HeaderTitle.BackgroundTransparency = 1
HeaderTitle.Text = "SERVIDOR"
HeaderTitle.TextColor3 = Colors.TextMain
HeaderTitle.TextSize = 12
HeaderTitle.Font = Enum.Font.GothamBold
HeaderTitle.TextXAlignment = Enum.TextXAlignment.Left

local HeaderStatus = Instance.new("TextLabel")
HeaderStatus.Parent = Header
HeaderStatus.Size = UDim2.new(0, RightW - 154, 0, 15)
HeaderStatus.Position = UDim2.new(0, 12, 0, 24)
HeaderStatus.BackgroundTransparency = 1
HeaderStatus.Text = StatusMessage
HeaderStatus.TextColor3 = Colors.AccentBright
HeaderStatus.TextSize = 10
HeaderStatus.Font = Enum.Font.GothamMedium
HeaderStatus.TextTruncate = Enum.TextTruncate.AtEnd
HeaderStatus.TextXAlignment = Enum.TextXAlignment.Left

local TargetPill = Instance.new("TextLabel")
TargetPill.Parent = Header
TargetPill.Size = UDim2.new(0, 98, 0, 24)
TargetPill.Position = UDim2.new(1, -140, 0.5, -12)
TargetPill.BackgroundColor3 = Colors.BgInput
TargetPill.Text = "Alvos: 0"
TargetPill.TextColor3 = Colors.Cyan
TargetPill.TextSize = 10
TargetPill.Font = Enum.Font.GothamBold
Instance.new("UICorner", TargetPill).CornerRadius = UDim.new(0, 7)

local targetStroke = Instance.new("UIStroke")
targetStroke.Parent = TargetPill
targetStroke.Color = Colors.Border
targetStroke.Thickness = 1

local MinBtn = Instance.new("TextButton")
MinBtn.Parent = Header
MinBtn.Size = UDim2.new(0, 28, 0, 28)
MinBtn.Position = UDim2.new(1, -36, 0.5, -14)
MinBtn.BackgroundColor3 = Colors.AccentSoft
MinBtn.Text = "-"
MinBtn.TextColor3 = Colors.TextMain
MinBtn.TextSize = 16
MinBtn.Font = Enum.Font.GothamBold
Instance.new("UICorner", MinBtn).CornerRadius = UDim.new(0, 8)
MinBtn.MouseButton1Click:Connect(function()
    Window.Visible = false
end)

local PageContainer = Instance.new("Frame")
PageContainer.Parent = Window
PageContainer.Size = UDim2.new(0, PageW, 0, PageH)
PageContainer.Position = UDim2.new(0, SideW + 12, 0, 58)
PageContainer.BackgroundTransparency = 1

local Tabs = {}

local function NewTab(name)
    local page = Instance.new("ScrollingFrame")
    page.Parent = PageContainer
    page.Size = UDim2.new(1, 0, 1, 0)
    page.BackgroundTransparency = 1
    page.Visible = false
    page.ScrollBarThickness = 3
    page.ScrollBarImageColor3 = Colors.Accent
    page.BorderSizePixel = 0
    page.AutomaticCanvasSize = Enum.AutomaticSize.Y
    page.CanvasSize = UDim2.new(0, 0, 0, 0)

    local lay = Instance.new("UIListLayout")
    lay.Parent = page
    lay.Padding = UDim.new(0, 6)

    local btn = Instance.new("TextButton")
    btn.Parent = TabHolder
    btn.Size = UDim2.new(1, -4, 0, 34)
    btn.BackgroundColor3 = Colors.BgCard
    btn.Text = name
    btn.TextColor3 = Colors.TextSub
    btn.TextSize = 11
    btn.Font = Enum.Font.GothamBold
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 9)

    local tStroke = Instance.new("UIStroke")
    tStroke.Parent = btn
    tStroke.Color = Colors.Border
    tStroke.Thickness = 1

    btn.MouseButton1Click:Connect(function()
        for _, t in ipairs(Tabs) do
            t.Page.Visible = false
            t.Btn.BackgroundColor3 = Colors.BgCard
            t.Btn.TextColor3 = Colors.TextSub
            t.Stroke.Color = Colors.Border
        end
        page.Visible = true
        btn.BackgroundColor3 = Colors.AccentSoft
        btn.TextColor3 = Colors.TextMain
        tStroke.Color = Colors.Accent
        HeaderTitle.Text = string.upper(name)
    end)

    table.insert(Tabs, { Page = page, Btn = btn, Stroke = tStroke })
    return page
end

local RowW = PageW - 6

local function AddSection(page, title)
    local sec = Instance.new("TextLabel")
    sec.Parent = page
    sec.Size = UDim2.new(0, RowW, 0, 18)
    sec.BackgroundTransparency = 1
    sec.Text = string.upper(title)
    sec.TextColor3 = Colors.AccentBright
    sec.TextSize = 10
    sec.Font = Enum.Font.GothamBold
    sec.TextXAlignment = Enum.TextXAlignment.Left
end

local function AddInfoCard(page, initialText, textColor)
    local card = Instance.new("Frame")
    card.Parent = page
    card.Size = UDim2.new(0, RowW, 0, 34)
    card.BackgroundColor3 = Colors.BgCard
    Instance.new("UICorner", card).CornerRadius = UDim.new(0, 9)

    local cStroke = Instance.new("UIStroke")
    cStroke.Parent = card
    cStroke.Color = Colors.Border
    cStroke.Thickness = 1

    local lbl = Instance.new("TextLabel")
    lbl.Parent = card
    lbl.Size = UDim2.new(1, -18, 1, 0)
    lbl.Position = UDim2.new(0, 10, 0, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = tostring(initialText or "")
    lbl.TextColor3 = textColor or Colors.TextMain
    lbl.TextSize = 11
    lbl.Font = Enum.Font.GothamMedium
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.TextTruncate = Enum.TextTruncate.AtEnd

    return lbl
end

local function AddActionButton(page, text, accentColor, onClick)
    local btn = Instance.new("TextButton")
    btn.Parent = page
    btn.Size = UDim2.new(0, RowW, 0, 34)
    btn.BackgroundColor3 = Colors.BgCard
    btn.Text = text
    btn.TextColor3 = accentColor or Colors.TextMain
    btn.TextSize = 11
    btn.Font = Enum.Font.GothamBold
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 9)

    local bStroke = Instance.new("UIStroke")
    bStroke.Parent = btn
    bStroke.Color = Colors.Border
    bStroke.Thickness = 1

    btn.MouseButton1Click:Connect(function()
        pcall(onClick)
    end)
    return btn
end

local function AddToggle(page, text, initial, onToggle)
    local state = initial == true
    local card = Instance.new("Frame")
    card.Parent = page
    card.Size = UDim2.new(0, RowW, 0, 36)
    card.BackgroundColor3 = Colors.BgCard
    Instance.new("UICorner", card).CornerRadius = UDim.new(0, 9)

    local cStroke = Instance.new("UIStroke")
    cStroke.Parent = card
    cStroke.Color = state and Colors.Accent or Colors.Border
    cStroke.Thickness = 1

    local lbl = Instance.new("TextLabel")
    lbl.Parent = card
    lbl.Size = UDim2.new(0, RowW - 66, 1, 0)
    lbl.Position = UDim2.new(0, 10, 0, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = text
    lbl.TextColor3 = Colors.TextMain
    lbl.TextSize = 11
    lbl.Font = Enum.Font.GothamMedium
    lbl.TextXAlignment = Enum.TextXAlignment.Left

    local badge = Instance.new("TextLabel")
    badge.Parent = card
    badge.Size = UDim2.new(0, 44, 0, 22)
    badge.Position = UDim2.new(0, RowW - 52, 0, 7)
    badge.BackgroundColor3 = state and Colors.AccentSoft or Colors.BgInput
    badge.Text = state and "ON" or "OFF"
    badge.TextColor3 = state and Colors.AccentBright or Colors.TextSub
    badge.TextSize = 10
    badge.Font = Enum.Font.GothamBold
    Instance.new("UICorner", badge).CornerRadius = UDim.new(0, 7)

    local btn = Instance.new("TextButton")
    btn.Parent = card
    btn.Size = UDim2.new(1, 0, 1, 0)
    btn.BackgroundTransparency = 1
    btn.Text = ""

    local function ApplyVisual(newState, fireCallback)
        state = newState == true
        badge.Text = state and "ON" or "OFF"
        badge.BackgroundColor3 = state and Colors.AccentSoft or Colors.BgInput
        badge.TextColor3 = state and Colors.AccentBright or Colors.TextSub
        cStroke.Color = state and Colors.Accent or Colors.Border
        if fireCallback then
            pcall(onToggle, state)
        end
    end

    btn.MouseButton1Click:Connect(function()
        ApplyVisual(not state, true)
    end)

    return function(newState)
        ApplyVisual(newState, false)
    end
end

local function AddSlider(page, label, minVal, maxVal, startVal, stepDecimals, onChange)
    local card = Instance.new("Frame")
    card.Parent = page
    card.Size = UDim2.new(0, RowW, 0, 44)
    card.BackgroundColor3 = Colors.BgCard
    Instance.new("UICorner", card).CornerRadius = UDim.new(0, 9)

    local cStroke = Instance.new("UIStroke")
    cStroke.Parent = card
    cStroke.Color = Colors.Border
    cStroke.Thickness = 1

    local lbl = Instance.new("TextLabel")
    lbl.Parent = card
    lbl.Size = UDim2.new(0, RowW - 16, 0, 16)
    lbl.Position = UDim2.new(0, 10, 0, 4)
    lbl.BackgroundTransparency = 1
    lbl.Text = label .. ": " .. tostring(startVal)
    lbl.TextColor3 = Colors.TextMain
    lbl.TextSize = 11
    lbl.Font = Enum.Font.GothamMedium
    lbl.TextXAlignment = Enum.TextXAlignment.Left

    local trackW = RowW - 20
    local track = Instance.new("Frame")
    track.Parent = card
    track.Size = UDim2.new(0, trackW, 0, 8)
    track.Position = UDim2.new(0, 10, 0, 26)
    track.BackgroundColor3 = Colors.BgInput
    Instance.new("UICorner", track).CornerRadius = UDim.new(1, 0)

    local frac = math.clamp((startVal - minVal) / math.max(maxVal - minVal, 0.0001), 0, 1)
    local fill = Instance.new("Frame")
    fill.Parent = track
    fill.Size = UDim2.new(0, math.max(4, math.floor(trackW * frac)), 0, 8)
    fill.BackgroundColor3 = Colors.AccentBright
    Instance.new("UICorner", fill).CornerRadius = UDim.new(1, 0)

    local function SetValue(newVal, fireCallback)
        local clamped = math.clamp(tonumber(newVal) or minVal, minVal, maxVal)
        local val
        if stepDecimals and stepDecimals > 0 then
            local mult = 10 ^ stepDecimals
            val = math.floor(clamped * mult + 0.5) / mult
        else
            val = math.floor(clamped + 0.5)
        end
        local alpha = math.clamp((val - minVal) / math.max(maxVal - minVal, 0.0001), 0, 1)
        fill.Size = UDim2.new(0, math.max(4, math.floor(track.AbsoluteSize.X * alpha)), 0, 8)
        lbl.Text = label .. ": " .. tostring(val)
        if fireCallback then
            pcall(onChange, val)
        end
    end

    local dragging = false
    local function UpdateFromInput(input)
        local alpha = math.clamp((input.Position.X - track.AbsolutePosition.X) / math.max(track.AbsoluteSize.X, 1), 0, 1)
        local rawVal = minVal + (maxVal - minVal) * alpha
        SetValue(rawVal, true)
    end

    track.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            cStroke.Color = Colors.Accent
            UpdateFromInput(input)
        end
    end)
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
            cStroke.Color = Colors.Border
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            UpdateFromInput(input)
        end
    end)

    return function(newVal)
        SetValue(newVal, false)
    end
end

local function AddInput(page, placeholder, defaultVal, onSubmit)
    local card = Instance.new("Frame")
    card.Parent = page
    card.Size = UDim2.new(0, RowW, 0, 36)
    card.BackgroundColor3 = Colors.BgCard
    Instance.new("UICorner", card).CornerRadius = UDim.new(0, 9)

    local cStroke = Instance.new("UIStroke")
    cStroke.Parent = card
    cStroke.Color = Colors.Border
    cStroke.Thickness = 1

    local tb = Instance.new("TextBox")
    tb.Parent = card
    tb.Size = UDim2.new(0, RowW - 16, 0, 26)
    tb.Position = UDim2.new(0, 8, 0, 5)
    tb.BackgroundColor3 = Colors.BgInput
    tb.PlaceholderText = placeholder
    tb.Text = tostring(defaultVal or "")
    tb.TextColor3 = Colors.TextMain
    tb.PlaceholderColor3 = Colors.TextSub
    tb.TextSize = 11
    tb.Font = Enum.Font.GothamMedium
    tb.ClearTextOnFocus = false
    Instance.new("UICorner", tb).CornerRadius = UDim.new(0, 7)

    tb.Focused:Connect(function() cStroke.Color = Colors.Accent end)
    tb.FocusLost:Connect(function()
        cStroke.Color = Colors.Border
        pcall(onSubmit, tb.Text)
    end)

    return tb
end

local ServerTab = NewTab("Servidor")
local MainTab = NewTab("Principal")
local FlyTab = NewTab("Voo")
local EspTab = NewTab("ESP")
local EventTab = NewTab("Evento")
local SecretTab = NewTab("Secreto")

Tabs[1].Page.Visible = true
Tabs[1].Btn.BackgroundColor3 = Colors.AccentSoft
Tabs[1].Btn.TextColor3 = Colors.TextMain
Tabs[1].Stroke.Color = Colors.Accent

-- Aba Servidor
AddSection(ServerTab, "Informacoes do Servidor")
local LblPlayers = AddInfoCard(ServerTab, "Jogadores: " .. tostring(#Players:GetPlayers()) .. " / " .. tostring(Players.MaxPlayers), Colors.Cyan)
local LblPerf = AddInfoCard(ServerTab, "Ping: " .. tostring(GetPingMs()) .. " ms | FPS: " .. tostring(CurrentFps), Colors.Ok)
local LblUptime = AddInfoCard(ServerTab, "Tempo do Servidor: " .. FormatDuration(Workspace.DistributedGameTime), Colors.TextMain)
local LblPlace = AddInfoCard(ServerTab, "Place ID: " .. tostring(game.PlaceId), Colors.AccentBright)
local LblJob = AddInfoCard(ServerTab, "Job ID: " .. tostring(game.JobId ~= "" and game.JobId or "Studio/Local"), Colors.TextSub)

-- Aba Principal
AddSection(MainTab, "Tipos de Ataque (Multi-NPC)")
AddToggle(MainTab, "Ataque 1: Fast Attack (Multi-NPC ON)", Cfg.PacketFastAttack, function(v) Cfg.PacketFastAttack = v end)
AddSlider(MainTab, "Alcance Multi-NPC (Fast Attack)", 20, 1500, Cfg.MultiTargetRadius, 0, function(v) Cfg.MultiTargetRadius = math.clamp(v, 20, 1500) end)
AddToggle(MainTab, "Ataque 2: Ataque Supremo", Cfg.SupremeAttack, function(v) Cfg.SupremeAttack = v end)
AddSlider(MainTab, "Delay Ataques (s)", 0.02, 1.0, Cfg.PacketInterval, 2, function(v) Cfg.PacketInterval = v end)
AddSlider(MainTab, "Alcance Ataque Supremo", 30, 1500, Cfg.SupremeRange, 0, function(v) Cfg.SupremeRange = math.clamp(v, 30, 1500) end)
AddInput(MainTab, "Pacotes por Rajada (Ex: 5)", tostring(Cfg.PacketBurstCount), function(txt)
    local num = tonumber(txt)
    if num then Cfg.PacketBurstCount = math.clamp(num, 1, 15) end
end)

AddSection(MainTab, "Ciclo Missao <-> Farm Level")
UISync.SetQuestState = AddToggle(MainTab, "Auto Pegar Missao (Desliga ao Pegar)", Cfg.AutoQuest, function(v)
    SetQuestMode(v)
end)
UISync.SetFarmState = AddToggle(MainTab, "Auto Farm Level", Cfg.AutoFarmLevel, function(v)
    SetFarmLevelMode(v)
end)
AddToggle(MainTab, "Ciclo Automatico Missao <-> Farm", Cfg.QuestLoopCycle, function(v)
    Cfg.QuestLoopCycle = v
end)
AddToggle(MainTab, "Farmar Inimigos Proximos", Cfg.FarmNearby, function(v)
    Cfg.FarmNearby = v
    if not v then ClearFarmFlightGoal() end
end)
AddSlider(MainTab, "Raio Inimigos Proximos", 20, 1500, Cfg.NearbyRadius, 0, function(v) Cfg.NearbyRadius = math.clamp(v, 20, 1500) end)
AddToggle(MainTab, "Auto Coleta Fruta", Cfg.AutoCollectFruit, function(v)
    Cfg.AutoCollectFruit = v
    if not v then ClearFarmFlightGoal() end
end)
AddToggle(MainTab, "Auto Equipar Arma", Cfg.AutoEquip, function(v) Cfg.AutoEquip = v end)
AddInput(MainTab, "Nome da Arma (opcional)", Cfg.SelectWeapon, function(t) Cfg.SelectWeapon = t end)

-- Aba Voo
AddSection(FlyTab, "Voo de Farm (1 a 200)")
AddToggle(FlyTab, "Ativar Voo de Farm", Cfg.FarmFlightEnabled, function(v)
    Cfg.FarmFlightEnabled = v
    if not v then DestroyFlightMovers() end
end)

local SpeedInputBox = nil
local syncFlightSlider = AddSlider(FlyTab, "Velocidade do Voo (1-200)", 1, 200, Cfg.FarmFlightSpeed, 0, function(v)
    local clamped = math.clamp(v, 1, 200)
    Cfg.FarmFlightSpeed = clamped
    if SpeedInputBox then
        SpeedInputBox.Text = tostring(clamped)
    end
end)

SpeedInputBox = AddInput(FlyTab, "Editar Velocidade (1 a 200)", tostring(Cfg.FarmFlightSpeed), function(txt)
    local num = tonumber(txt)
    if num then
        local clamped = math.clamp(math.floor(num + 0.5), 1, 200)
        Cfg.FarmFlightSpeed = clamped
        SpeedInputBox.Text = tostring(clamped)
        syncFlightSlider(clamped)
    else
        SpeedInputBox.Text = tostring(Cfg.FarmFlightSpeed)
    end
end)

UISync.SetFlightSpeedValue = function(val)
    local clamped = math.clamp(math.floor(tonumber(val) or 50), 1, 200)
    Cfg.FarmFlightSpeed = clamped
    syncFlightSlider(clamped)
    if SpeedInputBox then
        SpeedInputBox.Text = tostring(clamped)
    end
end

AddToggle(FlyTab, "Andar em Cima da Agua", Cfg.WaterWalk, function(v)
    Cfg.WaterWalk = v
    if not v then
        pcall(function()
            local wp = Workspace:FindFirstChild("EclipseXHub_WaterWalkPart")
            if wp then wp.CanCollide = false wp.Position = Vector3.new(0, -5000, 0) end
        end)
    end
end)

-- Aba ESP
AddSection(EspTab, "Visualizacao ESP")
AddToggle(EspTab, "ESP Jogadores", Cfg.EspPlayers, function(v) Cfg.EspPlayers = v end)
AddToggle(EspTab, "ESP NPCs / Inimigos", Cfg.EspNpcs, function(v) Cfg.EspNpcs = v end)
AddToggle(EspTab, "ESP Fruit", Cfg.EspFruit, function(v) Cfg.EspFruit = v end)
AddToggle(EspTab, "Mostrar Distancia (m)", Cfg.EspShowDistance, function(v) Cfg.EspShowDistance = v end)
AddSlider(EspTab, "Alcance do ESP (m)", 100, 5000, Cfg.EspMaxDistance, 0, function(v) Cfg.EspMaxDistance = math.clamp(v, 100, 5000) end)

-- Auto Click Fixo para Evento de Natal (nao se move sozinho na tela)
local FixedClickGui = Instance.new("ScreenGui")
FixedClickGui.Name = "EclipseXHub_FixedClickGui"
FixedClickGui.ResetOnSpawn = false
FixedClickGui.IgnoreGuiInset = true
FixedClickGui.DisplayOrder = 5002
FixedClickGui.Enabled = false
FixedClickGui.Parent = GuiParent

local FixedMarker = Instance.new("TextLabel")
FixedMarker.Parent = FixedClickGui
FixedMarker.Size = UDim2.new(0, 44, 0, 44)
FixedMarker.AnchorPoint = Vector2.new(0.5, 0.5)
FixedMarker.Position = UDim2.new(0, FixedClickPos.X, 0, FixedClickPos.Y)
FixedMarker.BackgroundColor3 = Colors.AccentSoft
FixedMarker.BackgroundTransparency = 0.2
FixedMarker.Text = "CLICK"
FixedMarker.TextColor3 = Colors.Warn
FixedMarker.TextSize = 10
FixedMarker.Font = Enum.Font.GothamBold
Instance.new("UICorner", FixedMarker).CornerRadius = UDim.new(1, 0)

local fmStroke = Instance.new("UIStroke")
fmStroke.Parent = FixedMarker
fmStroke.Color = Colors.Warn
fmStroke.Thickness = 2

local function UpdateFixedClickVisual()
    pcall(function()
        FixedMarker.Position = UDim2.new(0, FixedClickPos.X, 0, FixedClickPos.Y)
        FixedClickGui.Enabled = (Cfg.ChristmasFarm == true and Cfg.ChristmasFixedClick == true)
    end)
end

local function PerformFixedScreenClick()
    if not Cfg.ChristmasFarm or not Cfg.ChristmasFixedClick then return end
    local x, y = FixedClickPos.X, FixedClickPos.Y
    pcall(function()
        if VirtualInputManager and type(VirtualInputManager.SendMouseButtonEvent) == "function" then
            VirtualInputManager:SendMouseButtonEvent(x, y, 0, true, game, 1)
            task.wait(0.02)
            VirtualInputManager:SendMouseButtonEvent(x, y, 0, false, game, 1)
        elseif typeof(mouse1click) == "function" then
            mouse1click()
        end
    end)
end

-- Aba Evento
AddSection(EventTab, "Timer do Evento de Natal")
local LblXmasTimer = AddInfoCard(EventTab, GetChristmasLiveTimerText(), Colors.FruitEsp)

AddSection(EventTab, "Evento de Natal + Auto Click Fixo")
AddToggle(EventTab, "Auto Farm Evento de Natal", Cfg.ChristmasFarm, function(v)
    Cfg.ChristmasFarm = v
    if v then
        local cam = Workspace.CurrentCamera
        if cam then
            FixedClickPos = Vector2.new(math.floor(cam.ViewportSize.X * 0.55), math.floor(cam.ViewportSize.Y * 0.6))
        end
    else
        ClearFarmFlightGoal()
    end
    UpdateFixedClickVisual()
end)
AddToggle(EventTab, "Auto Click Fixo (Nao Move na Tela)", Cfg.ChristmasFixedClick, function(v)
    Cfg.ChristmasFixedClick = v
    UpdateFixedClickVisual()
end)
AddToggle(EventTab, "Auto Coletar Presentes / Itens", Cfg.ChristmasCollect, function(v) Cfg.ChristmasCollect = v end)
AddInput(EventTab, "Filtro Natal (ex: Santa, Gift)", Cfg.ChristmasFilter, function(t) Cfg.ChristmasFilter = t end)

-- Aba Secreto (Missoes Secretas do Sea 1)
AddSection(SecretTab, "Missoes Secretas - Sea 1")
AddInfoCard(SecretTab, "1. Rich Man (Saber): Pegue Reliquia na Jungle e fale com Rich Man.", Colors.Cyan)
AddInfoCard(SecretTab, "2. Torch + Cup + Bowl: Jungle -> Desert -> Frozen Village -> Mob Leader.", Colors.AccentBright)
AddInfoCard(SecretTab, "3. Shanks / Saber Expert: Derrote Mob Leader e abra a porta da Jungle.", Colors.Warn)

AddActionButton(SecretTab, "Ir ate Rich Man (Jungle)", Colors.Cyan, function()
    SetFarmFlightGoal(CFrame.new(-1612.0, 36.9, 148.5))
    StatusMessage = "Secreto: Indo ate Rich Man"
end)
AddActionButton(SecretTab, "Ir ate Tocha / Relic (Jungle)", Colors.AccentBright, function()
    SetFarmFlightGoal(CFrame.new(-1610.0, 36.9, 152.0))
    StatusMessage = "Secreto: Indo ate area da Tocha"
end)
AddActionButton(SecretTab, "Ir ate Mob Leader (Jungle)", Colors.Warn, function()
    SetFarmFlightGoal(CFrame.new(-2850.0, 7.4, 5330.0))
    StatusMessage = "Secreto: Indo ate Mob Leader"
end)
AddActionButton(SecretTab, "Ir ate Saber Expert (Jungle)", Colors.Ok, function()
    SetFarmFlightGoal(CFrame.new(-1420.0, 29.9, 8.0))
    StatusMessage = "Secreto: Indo ate Saber Expert"
end)
AddActionButton(SecretTab, "Ir ate Ice Admiral / Awaken NPC", Colors.FruitEsp, function()
    SetFarmFlightGoal(CFrame.new(1290.0, 28.0, -1320.0))
    StatusMessage = "Secreto: Indo ate Frozen Village"
end)

-- Botao flutuante EX
local ToggleGui = Instance.new("ScreenGui")
ToggleGui.Name = "EclipseXHub_ToggleGui"
ToggleGui.ResetOnSpawn = false
ToggleGui.IgnoreGuiInset = true
ToggleGui.DisplayOrder = 5001
ToggleGui.Parent = GuiParent

local FloatBtn = Instance.new("TextButton")
FloatBtn.Parent = ToggleGui
FloatBtn.Size = UDim2.new(0, 48, 0, 48)
FloatBtn.Position = UDim2.new(0, 14, 0, 130)
FloatBtn.BackgroundColor3 = Colors.AccentSoft
FloatBtn.Text = "EX"
FloatBtn.TextColor3 = Colors.TextMain
FloatBtn.TextSize = 14
FloatBtn.Font = Enum.Font.GothamBold
FloatBtn.Active = true
FloatBtn.Draggable = true
Instance.new("UICorner", FloatBtn).CornerRadius = UDim.new(1, 0)

local fStroke = Instance.new("UIStroke")
fStroke.Parent = FloatBtn
fStroke.Color = Colors.AccentBright
fStroke.Thickness = 1.4

FloatBtn.MouseButton1Click:Connect(function()
    Window.Visible = not Window.Visible
end)

-- ========================================================
-- VOO, AGUA, COMBATE MULTI-ALVO, ESP E CICLO DE MISSAO
-- ========================================================
local WaterPlatform = Instance.new("Part")
WaterPlatform.Name = "EclipseXHub_WaterWalkPart"
WaterPlatform.Size = Vector3.new(26, 1, 26)
WaterPlatform.Anchored = true
WaterPlatform.CanCollide = false
WaterPlatform.Transparency = 1
WaterPlatform.Material = Enum.Material.SmoothPlastic
WaterPlatform.Parent = Workspace

local function EnsureFlightMovers(root)
    if not FlightVel or FlightVel.Parent ~= root then
        pcall(function()
            if FlightVel then FlightVel:Destroy() end
            local bv = Instance.new("BodyVelocity")
            bv.Name = "EclipseFarmVel"
            bv.MaxForce = Vector3.new(1e5, 1e5, 1e5)
            bv.P = 900
            bv.Velocity = Vector3.zero
            bv.Parent = root
            FlightVel = bv
        end)
    end
    if not FlightGyro or FlightGyro.Parent ~= root then
        pcall(function()
            if FlightGyro then FlightGyro:Destroy() end
            local bg = Instance.new("BodyGyro")
            bg.Name = "EclipseFarmGyro"
            bg.MaxTorque = Vector3.new(1e5, 1e5, 1e5)
            bg.P = 1200
            bg.D = 140
            bg.CFrame = root.CFrame
            bg.Parent = root
            FlightGyro = bg
        end)
    end
end

pcall(function()
    RunService.Heartbeat:Connect(function()
        pcall(function()
            local char = GetChar()
            local hum = GetHum()
            local root = GetRoot()

            if not hum or hum.Health <= 0 or not root or not FarmFlightGoal or not Cfg.FarmFlightEnabled then
                DestroyFlightMovers()
                return
            end

            EnsureFlightMovers(root)

            if char then
                for _, part in ipairs(char:GetDescendants()) do
                    if part:IsA("BasePart") then
                        part.CanCollide = false
                    end
                end
            end

            local delta = FarmFlightGoal.Position - root.Position
            local dist = delta.Magnitude
            local maxSpeed = math.clamp(tonumber(Cfg.FarmFlightSpeed) or 50, 1, 200)

            if dist <= 3.0 then
                if FlightVel then FlightVel.Velocity = delta * 4 end
                if FlightGyro then
                    FlightGyro.CFrame = CFrame.lookAt(root.Position, FarmFlightGoal.Position + FarmFlightGoal.LookVector)
                end
                return
            end

            local desiredSpeed = math.min(maxSpeed, dist * 3.2)
            if FlightVel then
                FlightVel.Velocity = delta.Unit * desiredSpeed
            end
            if FlightGyro then
                local lookTarget = Vector3.new(FarmFlightGoal.Position.X, root.Position.Y, FarmFlightGoal.Position.Z)
                if (lookTarget - root.Position).Magnitude > 0.2 then
                    FlightGyro.CFrame = CFrame.lookAt(root.Position, lookTarget)
                end
            end
        end)
    end)
end)

pcall(function()
    RunService.Stepped:Connect(function()
        pcall(function()
            local hum = GetHum()
            local root = GetRoot()
            if not Cfg.WaterWalk or not hum or hum.Health <= 0 or not root or not WaterPlatform then
                if WaterPlatform then
                    WaterPlatform.CanCollide = false
                    WaterPlatform.Position = Vector3.new(0, -5000, 0)
                end
                return
            end
            if FarmFlightGoal ~= nil then
                WaterPlatform.CanCollide = false
                return
            end
            local params = RaycastParams.new()
            params.FilterType = Enum.RaycastFilterType.Exclude
            params.FilterDescendantsInstances = { GetChar(), WaterPlatform }
            params.IgnoreWater = false
            local ray = Workspace:Raycast(root.Position + Vector3.new(0, 6, 0), Vector3.new(0, -35, 0), params)
            if ray and ray.Material == Enum.Material.Water then
                WaterPlatform.CanCollide = true
                WaterPlatform.Position = Vector3.new(root.Position.X, ray.Position.Y - 0.5, root.Position.Z)
            else
                WaterPlatform.CanCollide = false
            end
        end)
    end)
end)

local CachedCombatRemotes = {}
local LastRemoteScan = 0

local function GetCombatRemotes()
    if tick() - LastRemoteScan < 10 and #CachedCombatRemotes > 0 then
        return CachedCombatRemotes
    end
    LastRemoteScan = tick()
    local found = {}
    pcall(function()
        local rootsToCheck = {}
        local net = ReplicatedStorage:FindFirstChild("Modules") and ReplicatedStorage.Modules:FindFirstChild("Net")
        if net then table.insert(rootsToCheck, net) end
        local remotes = ReplicatedStorage:FindFirstChild("Remotes")
        if remotes then table.insert(rootsToCheck, remotes) end
        for _, container in ipairs(rootsToCheck) do
            for _, obj in ipairs(container:GetDescendants()) do
                if obj:IsA("RemoteEvent") or obj:IsA("RemoteFunction") then
                    local n = string.lower(obj.Name)
                    if string.find(n, "registerhit") or string.find(n, "combat") or string.find(n, "hit") or string.find(n, "attack") or string.find(n, "swing") then
                        table.insert(found, obj)
                    end
                end
            end
        end
    end)
    CachedCombatRemotes = found
    return found
end

local function CollectNearbyHitTargets(rootPos, maxDist)
    local targets = {}
    pcall(function()
        local enemiesFolder = Workspace:FindFirstChild("Enemies")
        if enemiesFolder then
            for _, mob in ipairs(enemiesFolder:GetChildren()) do
                local hum = mob:FindFirstChildOfClass("Humanoid")
                local part = mob:FindFirstChild("HumanoidRootPart") or mob:FindFirstChildWhichIsA("BasePart")
                if hum and hum.Health > 0 and part and (part.Position - rootPos).Magnitude <= maxDist then
                    table.insert(targets, { mob, part })
                end
            end
        end
    end)
    table.sort(targets, function(a, b)
        return (a[2].Position - rootPos).Magnitude < (b[2].Position - rootPos).Magnitude
    end)
    NearbyNpcCount = #targets
    return targets
end

local function FireMultiTargetBatch(targets, includeEquip)
    local char = GetChar()
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    local root = char:FindFirstChild("HumanoidRootPart")
    if not hum or hum.Health <= 0 or not root or #targets == 0 then return end

    if includeEquip then EquipWeapon() end

    local tool = char:FindFirstChildOfClass("Tool")
    if tool and typeof(tool.Activate) == "function" then
        pcall(function() tool:Activate() end)
    end

    local remotes = GetCombatRemotes()
    local batchPairs = {}
    for _, pair in ipairs(targets) do
        table.insert(batchPairs, pair)
    end

    for _, remote in ipairs(remotes) do
        local n = string.lower(remote.Name)
        if remote:IsA("RemoteEvent") then
            if string.find(n, "registerhit") then
                pcall(function() remote:FireServer(targets[1][2], batchPairs) end)
                for _, pair in ipairs(targets) do
                    pcall(function() remote:FireServer(pair[2], { pair }) end)
                    pcall(function() remote:FireServer(pair[2]) end)
                end
            else
                pcall(function()
                    if tool then
                        remote:FireServer(tool, batchPairs)
                    else
                        remote:FireServer(root.CFrame, batchPairs)
                    end
                end)
                for _, pair in ipairs(targets) do
                    pcall(function()
                        if tool then
                            remote:FireServer(tool, { pair })
                        else
                            remote:FireServer(pair[2].CFrame)
                        end
                    end)
                end
            end
        end
    end
end

local function IsWorldFruitObject(obj)
    if not obj or not obj.Parent then return false end
    local char = GetChar()
    local bp = LocalPlayer and LocalPlayer:FindFirstChild("Backpack")
    if char and obj:IsDescendantOf(char) then return false end
    if bp and obj:IsDescendantOf(bp) then return false end
    local enemies = Workspace:FindFirstChild("Enemies")
    if enemies and obj:IsDescendantOf(enemies) then return false end

    local lowName = string.lower(obj.Name)
    local hasFruitWord = string.find(lowName, "fruit", 1, true) ~= nil
    local hasHandle = obj:FindFirstChild("Handle") ~= nil

    if obj:IsA("Tool") and (hasFruitWord or hasHandle) then return true end
    if obj:IsA("Model") and hasFruitWord then return true end
    if obj:IsA("BasePart") and hasFruitWord and not string.find(lowName, "tree", 1, true) and not string.find(lowName, "island", 1, true) then return true end
    return false
end

local function GetFruitPart(obj)
    if not obj then return nil end
    if obj:IsA("BasePart") then return obj end
    if obj:IsA("Model") or obj:IsA("Tool") then
        return obj:FindFirstChild("Handle") or obj:FindFirstChildWhichIsA("BasePart", true)
    end
    return nil
end

local function CollectWorldFruits(rootPos)
    local found = {}
    pcall(function()
        for _, obj in ipairs(Workspace:GetChildren()) do
            if IsWorldFruitObject(obj) then
                local part = GetFruitPart(obj)
                if part and part.Parent then
                    local dist = rootPos and (part.Position - rootPos).Magnitude or 0
                    table.insert(found, { Obj = obj, Part = part, Dist = dist, Name = obj.Name })
                end
            end
        end
    end)
    table.sort(found, function(a, b) return a.Dist < b.Dist end)
    return found
end

local function TriggerFruitPickup(fruitItem)
    if not fruitItem or not fruitItem.Obj then return end
    pcall(function()
        local prompt = fruitItem.Obj:FindFirstChildOfClass("ProximityPrompt", true)
        if prompt and typeof(fireproximityprompt) == "function" then fireproximityprompt(prompt) end
        local click = fruitItem.Obj:FindFirstChildOfClass("ClickDetector", true)
        if click and typeof(fireclickdetector) == "function" then fireclickdetector(click) end
        local root = GetRoot()
        if root and fruitItem.Part and typeof(firetouchinterest) == "function" then
            firetouchinterest(root, fruitItem.Part, 0)
            task.wait(0.03)
            firetouchinterest(root, fruitItem.Part, 1)
        end
    end)
end

local EspGui = Instance.new("ScreenGui")
EspGui.Name = "EclipseXHub_EspGui"
EspGui.ResetOnSpawn = false
EspGui.IgnoreGuiInset = true
EspGui.DisplayOrder = 4999
EspGui.Parent = GuiParent

local EspEntries = {}

local function EnsureEspFor(modelOrPart, tagName, color, customAdorneePart)
    if not modelOrPart or not modelOrPart.Parent then return nil end
    local entry = EspEntries[modelOrPart]
    if not entry then
        entry = {}
        pcall(function()
            local hl = Instance.new("Highlight")
            hl.Name = "EclipseEspHighlight"
            hl.FillTransparency = 0.65
            hl.OutlineTransparency = 0
            hl.FillColor = color
            hl.OutlineColor = color
            hl.Adornee = modelOrPart
            hl.Parent = EspGui
            entry.Highlight = hl
        end)
        pcall(function()
            local bb = Instance.new("BillboardGui")
            bb.Name = "EclipseEspTag"
            bb.Size = UDim2.new(0, 170, 0, 28)
            bb.StudsOffset = Vector3.new(0, 3.2, 0)
            bb.AlwaysOnTop = true
            bb.Parent = EspGui

            local lbl = Instance.new("TextLabel")
            lbl.Parent = bb
            lbl.Size = UDim2.new(1, 0, 1, 0)
            lbl.BackgroundTransparency = 1
            lbl.TextColor3 = color
            lbl.TextStrokeTransparency = 0.25
            lbl.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
            lbl.TextSize = 12
            lbl.Font = Enum.Font.GothamBold
            lbl.Text = tagName

            entry.Billboard = bb
            entry.Label = lbl
        end)
        EspEntries[modelOrPart] = entry
    end

    local rootPart = customAdorneePart or (modelOrPart:IsA("BasePart") and modelOrPart)
        or modelOrPart:FindFirstChild("HumanoidRootPart")
        or modelOrPart:FindFirstChild("Handle")
        or modelOrPart:FindFirstChildWhichIsA("BasePart", true)

    pcall(function()
        if rootPart and entry.Billboard then entry.Billboard.Adornee = rootPart end
        if entry.Highlight then
            entry.Highlight.Adornee = modelOrPart
            entry.Highlight.FillColor = color
            entry.Highlight.OutlineColor = color
        end
        if entry.Label then entry.Label.TextColor3 = color end
    end)
    return entry, rootPart
end

local function GetQuestForLevel(lvl)
    if lvl <= 9 then
        return "Bandit", "BanditQuest1", 1, CFrame.new(1060.94, 16.46, 1547.78), CFrame.new(1038.55, 41.30, 1576.51)
    elseif lvl <= 14 then
        return "Monkey", "JungleQuest", 1, CFrame.new(-1604.12, 36.85, 154.24), CFrame.new(-1448.14, 50.85, 63.61)
    elseif lvl <= 29 then
        return "Gorilla", "JungleQuest", 2, CFrame.new(-1601.66, 36.85, 153.39), CFrame.new(-1142.65, 40.46, -515.39)
    elseif lvl <= 39 then
        return "Pirate", "BuggyQuest1", 1, CFrame.new(-1140.18, 4.75, 3827.41), CFrame.new(-1201.09, 40.63, 3857.60)
    elseif lvl <= 59 then
        return "Brute", "BuggyQuest1", 2, CFrame.new(-1140.18, 4.75, 3827.41), CFrame.new(-1387.53, 24.59, 4100.96)
    elseif lvl <= 74 then
        return "Desert Bandit", "DesertQuest", 1, CFrame.new(896.52, 6.44, 4390.15), CFrame.new(985.00, 16.11, 4417.91)
    elseif lvl <= 89 then
        return "Desert Officer", "DesertQuest", 2, CFrame.new(896.52, 6.44, 4390.15), CFrame.new(1547.15, 14.45, 4381.80)
    elseif lvl <= 99 then
        return "Snow Bandit", "SnowQuest", 1, CFrame.new(1386.81, 87.27, -1298.36), CFrame.new(1356.30, 105.77, -1328.24)
    elseif lvl <= 119 then
        return "Snowman", "SnowQuest", 2, CFrame.new(1386.81, 87.27, -1298.36), CFrame.new(1218.80, 138.01, -1488.03)
    elseif lvl <= 149 then
        return "Chief Petty Officer", "MarineQuest2", 1, CFrame.new(-5035.50, 28.68, 4324.18), CFrame.new(-4931.16, 65.79, 4121.84)
    elseif lvl <= 174 then
        return "Sky Bandit", "SkyQuest", 1, CFrame.new(-4841.83, 717.67, -2623.96), CFrame.new(-4970.74, 294.54, -2890.11)
    elseif lvl <= 224 then
        return "Dark Master", "SkyQuest", 2, CFrame.new(-4841.83, 717.67, -2623.96), CFrame.new(-5220.59, 430.69, -2278.17)
    elseif lvl <= 274 then
        return "Toga Warrior", "ColosseumQuest", 1, CFrame.new(-1576.12, 7.39, -2983.31), CFrame.new(-1779.98, 44.61, -2736.35)
    elseif lvl <= 299 then
        return "Gladiator", "ColosseumQuest", 2, CFrame.new(-1576.12, 7.39, -2983.31), CFrame.new(-1274.76, 58.19, -3188.16)
    elseif lvl <= 329 then
        return "Military Soldier", "MagmaQuest", 1, CFrame.new(-5316.56, 12.24, 8517.30), CFrame.new(-5363.01, 41.51, 8548.47)
    else
        return "Military Spy", "MagmaQuest", 2, CFrame.new(-5316.56, 12.24, 8517.30), CFrame.new(-5787.99, 120.86, 8762.25)
    end
end

local function IsQuestVisible()
    local ok, vis = pcall(function()
        if not LocalPlayer then return false end
        local pg = LocalPlayer:FindFirstChild("PlayerGui")
        local main = pg and pg:FindFirstChild("Main")
        local q = main and main:FindFirstChild("Quest")
        return q and q.Visible == true
    end)
    return ok and vis == true
end

local function FindEnemyByName(targetName)
    local enemies = Workspace:FindFirstChild("Enemies")
    if not enemies then return nil end
    local lowTarget = string.lower(tostring(targetName or ""))
    for _, mob in ipairs(enemies:GetChildren()) do
        if lowTarget == "" or string.find(string.lower(mob.Name), lowTarget, 1, true) then
            local hum = mob:FindFirstChildOfClass("Humanoid")
            local hrp = mob:FindFirstChild("HumanoidRootPart")
            if hum and hum.Health > 0 and hrp then
                return mob, hrp
            end
        end
    end
    return nil
end

local function FindNearestEnemyInRadius(rootPos, maxRadius)
    local enemies = Workspace:FindFirstChild("Enemies")
    if not enemies then return nil end
    local bestMob, bestHrp = nil, nil
    local bestDist = math.clamp(tonumber(maxRadius) or 220, 20, 1500)
    for _, mob in ipairs(enemies:GetChildren()) do
        local hum = mob:FindFirstChildOfClass("Humanoid")
        local hrp = mob:FindFirstChild("HumanoidRootPart") or mob:FindFirstChildWhichIsA("BasePart")
        if hum and hum.Health > 0 and hrp then
            local d = (hrp.Position - rootPos).Magnitude
            if d <= bestDist then
                bestDist = d
                bestMob = mob
                bestHrp = hrp
            end
        end
    end
    return bestMob, bestHrp
end

local XmasTerms = { "christmas", "xmas", "santa", "holiday", "present", "gift", "snow", "elf", "candy", "natal" }

local function MatchesXmas(nameStr)
    if not nameStr or nameStr == "" then return false end
    local low = string.lower(nameStr)
    local custom = string.lower(tostring(Cfg.ChristmasFilter or ""))
    if custom ~= "" then return string.find(low, custom, 1, true) ~= nil end
    for _, term in ipairs(XmasTerms) do
        if string.find(low, term, 1, true) then return true end
    end
    return false
end

local function FindXmasTarget(root)
    local enemies = Workspace:FindFirstChild("Enemies")
    if enemies then
        for _, mob in ipairs(enemies:GetChildren()) do
            if MatchesXmas(mob.Name) then
                local hum = mob:FindFirstChildOfClass("Humanoid")
                local hrp = mob:FindFirstChild("HumanoidRootPart")
                if hum and hum.Health > 0 and hrp then
                    return "Enemy", hrp.CFrame * CFrame.new(0, 14, 0), mob.Name
                end
            end
        end
    end
    if Cfg.ChristmasCollect and root then
        for _, obj in ipairs(Workspace:GetChildren()) do
            if MatchesXmas(obj.Name) and (obj:IsA("BasePart") or obj:IsA("Model")) then
                local part = obj:IsA("BasePart") and obj or obj:FindFirstChildWhichIsA("BasePart")
                if part and part.Parent and (part.Position - root.Position).Magnitude <= 800 then
                    local prompt = obj:FindFirstChildOfClass("ProximityPrompt", true)
                    if prompt and typeof(fireproximityprompt) == "function" then pcall(fireproximityprompt, prompt) end
                    local click = obj:FindFirstChildOfClass("ClickDetector", true)
                    if click and typeof(fireclickdetector) == "function" then pcall(fireclickdetector, click) end
                    return "Pickup", part.CFrame * CFrame.new(0, 3, 0), obj.Name
                end
            end
        end
    end
    return nil
end

-- Loop de combate multi-alvo (atinge todos os NPCs proximos)
task.spawn(function()
    while true do
        pcall(function()
            local root = GetRoot()
            if root then
                local scanDist = math.max(tonumber(Cfg.MultiTargetRadius) or 180, tonumber(Cfg.SupremeRange) or 350)
                local allTargets = CollectNearbyHitTargets(root.Position, scanDist)
                local burst = tonumber(Cfg.PacketBurstCount) or 5

                if Cfg.PacketFastAttack then
                    local multiTargets = {}
                    local mRad = math.clamp(tonumber(Cfg.MultiTargetRadius) or 180, 20, 1500)
                    for _, pair in ipairs(allTargets) do
                        if pair[2] and (pair[2].Position - root.Position).Magnitude <= mRad then
                            table.insert(multiTargets, pair)
                        end
                    end
                    for _ = 1, math.clamp(math.floor(burst), 1, 15) do
                        FireMultiTargetBatch(multiTargets, true)
                    end
                end

                if Cfg.SupremeAttack then
                    local supBurst = math.clamp(math.floor(burst) + 2, 2, 18)
                    for _ = 1, supBurst do
                        FireMultiTargetBatch(allTargets, true)
                    end
                end
            end
        end)
        task.wait(math.clamp(tonumber(Cfg.PacketInterval) or 0.05, 0.02, 1.0))
    end
end)

-- Loop de Auto Click Fixo no Evento de Natal
task.spawn(function()
    while true do
        if Cfg.ChristmasFarm and Cfg.ChristmasFixedClick then
            UpdateFixedClickVisual()
            PerformFixedScreenClick()
            task.wait(0.12)
        else
            UpdateFixedClickVisual()
            task.wait(0.25)
        end
    end
end)

-- Loop de ESP
task.spawn(function()
    while true do
        pcall(function()
            local myRoot = GetRoot()
            local activeSet = {}
            local maxDist = math.clamp(tonumber(Cfg.EspMaxDistance) or 1500, 100, 5000)

            if Cfg.EspPlayers and myRoot then
                for _, plr in ipairs(Players:GetPlayers()) do
                    if plr ~= LocalPlayer and plr.Character then
                        local hum = plr.Character:FindFirstChildOfClass("Humanoid")
                        local hrp = plr.Character:FindFirstChild("HumanoidRootPart")
                        if hum and hum.Health > 0 and hrp then
                            local dist = (hrp.Position - myRoot.Position).Magnitude
                            if dist <= maxDist then
                                activeSet[plr.Character] = true
                                local entry = EnsureEspFor(plr.Character, plr.DisplayName, Colors.PlayerEsp)
                                if entry and entry.Label then
                                    entry.Label.Text = Cfg.EspShowDistance and (plr.DisplayName .. " [" .. tostring(math.floor(dist)) .. "m]") or plr.DisplayName
                                end
                            end
                        end
                    end
                end
            end

            if Cfg.EspNpcs and myRoot then
                local enemiesFolder = Workspace:FindFirstChild("Enemies")
                if enemiesFolder then
                    for _, mob in ipairs(enemiesFolder:GetChildren()) do
                        local hum = mob:FindFirstChildOfClass("Humanoid")
                        local hrp = mob:FindFirstChild("HumanoidRootPart") or mob:FindFirstChildWhichIsA("BasePart")
                        if hum and hum.Health > 0 and hrp then
                            local dist = (hrp.Position - myRoot.Position).Magnitude
                            if dist <= maxDist then
                                activeSet[mob] = true
                                local entry = EnsureEspFor(mob, mob.Name, Colors.EnemyEsp)
                                if entry and entry.Label then
                                    entry.Label.Text = Cfg.EspShowDistance and (mob.Name .. " [" .. tostring(math.floor(dist)) .. "m]") or mob.Name
                                end
                            end
                        end
                    end
                end
            end

            if Cfg.EspFruit and myRoot then
                for _, fItem in ipairs(CollectWorldFruits(myRoot.Position)) do
                    if fItem.Dist <= maxDist then
                        activeSet[fItem.Obj] = true
                        local entry = EnsureEspFor(fItem.Obj, "[Fruta] " .. fItem.Name, Colors.FruitEsp, fItem.Part)
                        if entry and entry.Label then
                            entry.Label.Text = Cfg.EspShowDistance and ("[Fruta] " .. fItem.Name .. " [" .. tostring(math.floor(fItem.Dist)) .. "m]") or ("[Fruta] " .. fItem.Name)
                        end
                    end
                end
            end

            for target, entry in pairs(EspEntries) do
                if not activeSet[target] or not target.Parent then
                    pcall(function()
                        if entry.Highlight then entry.Highlight:Destroy() end
                        if entry.Billboard then entry.Billboard:Destroy() end
                    end)
                    EspEntries[target] = nil
                end
            end
        end)
        task.wait(0.25)
    end
end)

-- Loop principal: Ciclo Missao <-> Farm Level + Fruta + Natal
task.spawn(function()
    while true do
        pcall(function()
            local hum = GetHum()
            local root = GetRoot()
            if hum and hum.Health > 0 and root then
                local questActiveNow = IsQuestVisible()

                -- Quando terminar a missao: desliga Auto Farm Level e religa Auto Pegar Missao
                if Cfg.QuestLoopCycle and HadQuestBefore and not questActiveNow and Cfg.AutoFarmLevel then
                    HadQuestBefore = false
                    SyncQuestAndFarmUI(true, false)
                    StatusMessage = "Missao concluida! Religando Auto Pegar Missao..."
                end

                if Cfg.AutoCollectFruit then
                    local fruits = CollectWorldFruits(root.Position)
                    local targetFruit = fruits[1]
                    if targetFruit and targetFruit.Part then
                        SetFarmFlightGoal(targetFruit.Part.CFrame * CFrame.new(0, 2.5, 0))
                        TriggerFruitPickup(targetFruit)
                        StatusMessage = "Coletando Fruta: " .. tostring(targetFruit.Name) .. " (" .. tostring(math.floor(targetFruit.Dist)) .. "m)"
                    else
                        ClearFarmFlightGoal()
                        StatusMessage = "Auto Fruta: Nenhuma fruta no mapa"
                    end
                elseif Cfg.ChristmasFarm then
                    EquipWeapon()
                    local kind, targetCF, label = FindXmasTarget(root)
                    if targetCF then
                        SetFarmFlightGoal(targetCF)
                        StatusMessage = "Natal (" .. tostring(kind) .. "): " .. tostring(label)
                    else
                        ClearFarmFlightGoal()
                        StatusMessage = "Natal: " .. GetChristmasLiveTimerText()
                    end
                elseif Cfg.AutoQuest then
                    local lvl = GetLevel()
                    local _, questName, questNum, qCF = GetQuestForLevel(lvl)
                    if not IsQuestVisible() then
                        if (root.Position - qCF.Position).Magnitude > 8 then
                            SetFarmFlightGoal(qCF)
                            StatusMessage = "Indo pegar missao Lv." .. lvl .. " (" .. tostring(questName) .. ")"
                        else
                            ClearFarmFlightGoal()
                            InvokeComm("StartQuest", questName, questNum)
                            task.wait(0.25)
                            if IsQuestVisible() then
                                HadQuestBefore = true
                                SyncQuestAndFarmUI(false, true)
                                StatusMessage = "Missao pega! Auto Farm Level ativado -> " .. tostring(questName)
                            else
                                StatusMessage = "Tentando pegar missao: " .. tostring(questName)
                            end
                        end
                    else
                        HadQuestBefore = true
                        SyncQuestAndFarmUI(false, true)
                        StatusMessage = "Missao ativa! Auto Farm Level -> " .. tostring(questName)
                    end
                elseif Cfg.AutoFarmLevel then
                    if IsQuestVisible() then HadQuestBefore = true end
                    EquipWeapon()
                    local lvl = GetLevel()
                    local monName, questName, _, _, mCF = GetQuestForLevel(lvl)
                    local _, mHrp = FindEnemyByName(monName)
                    if mHrp then
                        local abovePos = mHrp.Position + Vector3.new(0, 12, 0)
                        SetFarmFlightGoal(CFrame.lookAt(abovePos, mHrp.Position))
                        StatusMessage = "Farm Level Lv." .. lvl .. " -> " .. tostring(monName)
                    else
                        SetFarmFlightGoal(mCF)
                        StatusMessage = "Buscando " .. tostring(monName) .. " (" .. tostring(questName) .. ")"
                    end
                elseif Cfg.FarmNearby then
                    EquipWeapon()
                    local nearMob, nearHrp = FindNearestEnemyInRadius(root.Position, Cfg.NearbyRadius)
                    if nearMob and nearHrp then
                        local abovePos = nearHrp.Position + Vector3.new(0, 12, 0)
                        SetFarmFlightGoal(CFrame.lookAt(abovePos, nearHrp.Position))
                        StatusMessage = "Proximo -> " .. tostring(nearMob.Name)
                    else
                        ClearFarmFlightGoal()
                        StatusMessage = "Proximos: Nenhum inimigo no raio"
                    end
                else
                    ClearFarmFlightGoal()
                    StatusMessage = Cfg.WaterWalk and ("Andar na Agua ON | Alvos: " .. tostring(NearbyNpcCount)) or ("Pronto | Alvos: " .. tostring(NearbyNpcCount))
                end
            else
                ClearFarmFlightGoal()
            end
        end)
        task.wait(0.25)
    end
end)

-- Atualizacao visual da UI e stats
task.spawn(function()
    while task.wait(0.25) do
        pcall(function()
            HeaderStatus.Text = StatusMessage
            TargetPill.Text = "Alvos: " .. tostring(NearbyNpcCount)
            if LocalPlayer then
                InfoLbl.Text = LocalPlayer.DisplayName .. " | Lv." .. tostring(GetLevel())
            end
            LblPlayers.Text = "Jogadores: " .. tostring(#Players:GetPlayers()) .. " / " .. tostring(Players.MaxPlayers)
            LblPerf.Text = "Ping: " .. tostring(GetPingMs()) .. " ms | FPS: " .. tostring(CurrentFps)
            LblUptime.Text = "Tempo do Servidor: " .. FormatDuration(Workspace.DistributedGameTime)
            LblXmasTimer.Text = GetChristmasLiveTimerText()
        end)
    end
end)

print("[EclipseXHub] Carregado com sucesso.")
