--[[
    Killua Hub | Prison Life
    Menu em abas (lista lateral): Main, Aimbot, ESP, Player, Créditos
    Aimbot: agora é SILENT AIM (redireciona o raycast do tiro) + FOV que segue o mouse
    (no celular o FOV fica no centro da tela). Não mexe na câmera.
    Botão "-" no topo fecha o menu (vira um "+" arrastável); RightShift também abre/fecha
]]

----------------------------------------------------------------
-- SISTEMA DE KEY (bordas roxas + branco neon)
----------------------------------------------------------------
local isAdminKey = false -- vira true com a KEY_ADMIN ou a OWNER_KEY67
local isOwnerKey = false -- vira true só com a OWNER_KEY67

do
    local VALID_KEY = "KILLUA_LINDO6742"
    local ADMIN_KEY = "KEY_ADMIN"
    local OWNER_KEY = "OWNER_KEY67"

    local function KeyGate()
        local Players = game:GetService("Players")
        local CoreGui = game:GetService("CoreGui")
        local TweenService = game:GetService("TweenService")
        local lp = Players.LocalPlayer

        -- deixa tudo maiúsculo e remove espaços/caracteres estranhos (colar no celular costuma trazer lixo)
        local function clean(text)
            local t = string.upper(tostring(text or ""))
            t = t:gsub("[^%w_]", "")
            return t
        end

        local PURPLE = Color3.fromRGB(170, 70, 255)
        local DARK = Color3.fromRGB(14, 8, 26)
        local FIELD = Color3.fromRGB(26, 15, 46)
        local NEON = Color3.fromRGB(255, 255, 255)
        local SOFT = Color3.fromRGB(190, 170, 225)

        local gui = Instance.new("ScreenGui")
        gui.Name = "KilluaKey"
        gui.ResetOnSpawn = false
        gui.IgnoreGuiInset = true
        gui.DisplayOrder = 1000
        local okParent = pcall(function()
            gui.Parent = (gethui and gethui()) or lp:WaitForChild("PlayerGui")
        end)
        if not okParent or not gui.Parent then
            gui.Parent = CoreGui
        end

        -- brilho roxo atrás da janela
        local glow = Instance.new("Frame")
        glow.AnchorPoint = Vector2.new(0.5, 0.5)
        glow.Position = UDim2.fromScale(0.5, 0.5)
        glow.Size = UDim2.fromOffset(334, 214)
        glow.BackgroundTransparency = 1
        glow.Parent = gui
        Instance.new("UICorner", glow).CornerRadius = UDim.new(0, 20)
        local glowStroke = Instance.new("UIStroke")
        glowStroke.Color = PURPLE
        glowStroke.Thickness = 7
        glowStroke.Transparency = 0.8
        glowStroke.Parent = glow

        local frame = Instance.new("Frame")
        frame.AnchorPoint = Vector2.new(0.5, 0.5)
        frame.Position = UDim2.fromScale(0.5, 0.5)
        frame.Size = UDim2.fromOffset(320, 200)
        frame.BackgroundColor3 = DARK
        frame.BorderSizePixel = 0
        frame.Active = true
        frame.Parent = gui
        Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 16)
        local frameStroke = Instance.new("UIStroke")
        frameStroke.Color = PURPLE
        frameStroke.Thickness = 2.5
        frameStroke.Parent = frame

        local function neonLabel(text, size, y, height)
            local l = Instance.new("TextLabel")
            l.Size = UDim2.new(1, -28, 0, height)
            l.Position = UDim2.fromOffset(14, y)
            l.BackgroundTransparency = 1
            l.Font = Enum.Font.GothamBold
            l.TextSize = size
            l.TextColor3 = NEON
            l.Text = text
            l.Parent = frame
            local st = Instance.new("UIStroke")
            st.Color = NEON
            st.Thickness = 1.2
            st.Transparency = 0.6
            st.Parent = l
            return l
        end

        neonLabel("KILLUA HUB", 22, 12, 32)

        local sub = Instance.new("TextLabel")
        sub.Size = UDim2.new(1, -28, 0, 16)
        sub.Position = UDim2.fromOffset(14, 44)
        sub.BackgroundTransparency = 1
        sub.Font = Enum.Font.GothamMedium
        sub.TextSize = 12
        sub.TextColor3 = SOFT
        sub.Text = "Digite sua key para continuar"
        sub.Parent = frame

        local closeBtn = Instance.new("TextButton")
        closeBtn.Size = UDim2.fromOffset(26, 26)
        closeBtn.Position = UDim2.new(1, -36, 0, 10)
        closeBtn.BackgroundColor3 = FIELD
        closeBtn.Font = Enum.Font.GothamBold
        closeBtn.TextSize = 13
        closeBtn.TextColor3 = NEON
        closeBtn.Text = "X"
        closeBtn.AutoButtonColor = false
        closeBtn.Parent = frame
        Instance.new("UICorner", closeBtn).CornerRadius = UDim.new(0, 8)
        local closeStroke = Instance.new("UIStroke")
        closeStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        closeStroke.Color = PURPLE
        closeStroke.Thickness = 1.5
        closeStroke.Parent = closeBtn

        local box = Instance.new("TextBox")
        box.Size = UDim2.new(1, -36, 0, 40)
        box.Position = UDim2.fromOffset(18, 72)
        box.BackgroundColor3 = FIELD
        box.Font = Enum.Font.GothamMedium
        box.TextSize = 14
        box.TextColor3 = NEON
        box.PlaceholderText = "Cole a key aqui"
        box.PlaceholderColor3 = Color3.fromRGB(140, 120, 180)
        box.Text = ""
        box.ClearTextOnFocus = false
        box.Parent = frame
        Instance.new("UICorner", box).CornerRadius = UDim.new(0, 10)
        local boxStroke = Instance.new("UIStroke")
        boxStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        boxStroke.Color = PURPLE
        boxStroke.Thickness = 2
        boxStroke.Parent = box

        local verifyBtn = Instance.new("TextButton")
        verifyBtn.Size = UDim2.new(1, -36, 0, 40)
        verifyBtn.Position = UDim2.fromOffset(18, 122)
        verifyBtn.BackgroundColor3 = FIELD
        verifyBtn.Font = Enum.Font.GothamBold
        verifyBtn.TextSize = 15
        verifyBtn.TextColor3 = NEON
        verifyBtn.Text = "ENTRAR"
        verifyBtn.AutoButtonColor = false
        verifyBtn.Parent = frame
        Instance.new("UICorner", verifyBtn).CornerRadius = UDim.new(0, 10)
        local verifyStroke = Instance.new("UIStroke")
        verifyStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        verifyStroke.Color = PURPLE
        verifyStroke.Thickness = 2.5
        verifyStroke.Parent = verifyBtn
        local verifyGlow = Instance.new("UIStroke")
        verifyGlow.Color = NEON
        verifyGlow.Thickness = 1.2
        verifyGlow.Transparency = 0.6
        verifyGlow.ApplyStrokeMode = Enum.ApplyStrokeMode.Contextual
        verifyGlow.Parent = verifyBtn

        local status = Instance.new("TextLabel")
        status.Size = UDim2.new(1, -28, 0, 20)
        status.Position = UDim2.fromOffset(14, 172)
        status.BackgroundTransparency = 1
        status.Font = Enum.Font.GothamMedium
        status.TextSize = 12
        status.TextColor3 = SOFT
        status.Text = ""
        status.Parent = frame

        local result = nil

        local function shake()
            local base = frame.Position
            for _, dx in ipairs({ -8, 8, -5, 5, 0 }) do
                frame.Position = UDim2.new(base.X.Scale, base.X.Offset + dx, base.Y.Scale, base.Y.Offset)
                task.wait(0.04)
            end
            frame.Position = base
        end

        local function submit()
            if result ~= nil then return end
            local typed = clean(box.Text)
            if typed == VALID_KEY or typed == ADMIN_KEY or typed == OWNER_KEY then
                isOwnerKey = (typed == OWNER_KEY)
                isAdminKey = (typed == ADMIN_KEY) or isOwnerKey
                status.TextColor3 = NEON
                status.Text = "Key correta! Carregando..."
                task.wait(0.5)
                result = true
            else
                status.TextColor3 = Color3.fromRGB(255, 110, 150)
                status.Text = "Key inválida"
                shake()
            end
        end

        verifyBtn.MouseButton1Click:Connect(submit)
        box.FocusLost:Connect(function(enter)
            if enter then submit() end
        end)
        closeBtn.MouseButton1Click:Connect(function()
            result = false
        end)

        while result == nil do
            task.wait(0.1)
        end
        pcall(function() gui:Destroy() end)
        return result
    end

    if not KeyGate() then
        return
    end
end

----------------------------------------------------------------
-- ANIMAÇÃO DE ABERTURA (roda depois da key, antes do menu)
----------------------------------------------------------------
do
    local introGui = nil

    local function runIntro()
        local Players = game:GetService("Players")
        local TweenService = game:GetService("TweenService")
        local CoreGui = game:GetService("CoreGui")
        local lp = Players.LocalPlayer

        local PURPLE = Color3.fromRGB(170, 70, 255)
        local NEON = Color3.fromRGB(255, 255, 255)
        local SOFT = Color3.fromRGB(190, 170, 225)

        local gui = Instance.new("ScreenGui")
        gui.Name = "KilluaIntro"
        gui.ResetOnSpawn = false
        gui.IgnoreGuiInset = true
        gui.DisplayOrder = 1001
        local okParent = pcall(function()
            gui.Parent = (gethui and gethui()) or lp:WaitForChild("PlayerGui")
        end)
        if not okParent or not gui.Parent then
            gui.Parent = CoreGui
        end
        introGui = gui

        -- fundo escuro
        local overlay = Instance.new("Frame")
        overlay.Size = UDim2.fromScale(1, 1)
        overlay.BackgroundColor3 = Color3.fromRGB(8, 4, 16)
        overlay.BackgroundTransparency = 1
        overlay.BorderSizePixel = 0
        overlay.Parent = gui

        local box = Instance.new("Frame")
        box.AnchorPoint = Vector2.new(0.5, 0.5)
        box.Position = UDim2.fromScale(0.5, 0.5)
        box.Size = UDim2.fromOffset(340, 170)
        box.BackgroundTransparency = 1
        box.Parent = gui

        -- moldura roxa que pulsa
        local ring = Instance.new("Frame")
        ring.Size = UDim2.fromScale(1, 1)
        ring.BackgroundTransparency = 1
        ring.Parent = box
        Instance.new("UICorner", ring).CornerRadius = UDim.new(0, 18)
        local ringStroke = Instance.new("UIStroke")
        ringStroke.Color = PURPLE
        ringStroke.Thickness = 2.5
        ringStroke.Transparency = 1
        ringStroke.Parent = ring

        local title = Instance.new("TextLabel")
        title.Size = UDim2.new(1, 0, 0, 50)
        title.Position = UDim2.fromOffset(0, 18)
        title.BackgroundTransparency = 1
        title.Font = Enum.Font.GothamBold
        title.TextSize = 36
        title.TextColor3 = NEON
        title.TextTransparency = 1
        title.Text = ""
        title.Parent = box
        local titleStroke = Instance.new("UIStroke")
        titleStroke.Color = PURPLE
        titleStroke.Thickness = 2.5
        titleStroke.Transparency = 1
        titleStroke.Parent = title

        local sub = Instance.new("TextLabel")
        sub.Size = UDim2.new(1, 0, 0, 20)
        sub.Position = UDim2.fromOffset(0, 68)
        sub.BackgroundTransparency = 1
        sub.Font = Enum.Font.GothamMedium
        sub.TextSize = 13
        sub.TextColor3 = SOFT
        sub.TextTransparency = 1
        sub.Text = "P R I S O N   L I F E"
        sub.Parent = box

        local barBg = Instance.new("Frame")
        barBg.AnchorPoint = Vector2.new(0.5, 0)
        barBg.Position = UDim2.new(0.5, 0, 0, 114)
        barBg.Size = UDim2.fromOffset(240, 6)
        barBg.BackgroundColor3 = Color3.fromRGB(40, 20, 70)
        barBg.BackgroundTransparency = 1
        barBg.BorderSizePixel = 0
        barBg.Parent = box
        Instance.new("UICorner", barBg).CornerRadius = UDim.new(1, 0)
        local barStroke = Instance.new("UIStroke")
        barStroke.Color = PURPLE
        barStroke.Thickness = 1.5
        barStroke.Transparency = 1
        barStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        barStroke.Parent = barBg

        local fill = Instance.new("Frame")
        fill.Size = UDim2.fromScale(0, 1)
        fill.BackgroundColor3 = NEON
        fill.BackgroundTransparency = 1
        fill.BorderSizePixel = 0
        fill.Parent = barBg
        Instance.new("UICorner", fill).CornerRadius = UDim.new(1, 0)

        local status = Instance.new("TextLabel")
        status.Size = UDim2.new(1, 0, 0, 18)
        status.Position = UDim2.fromOffset(0, 128)
        status.BackgroundTransparency = 1
        status.Font = Enum.Font.GothamMedium
        status.TextSize = 12
        status.TextColor3 = SOFT
        status.TextTransparency = 1
        status.Text = "Iniciando..."
        status.Parent = box

        -- {objeto, propriedade, valor visível}
        local visible = {
            { ringStroke, "Transparency", 0 },
            { title, "TextTransparency", 0 },
            { titleStroke, "Transparency", 0.35 },
            { barBg, "BackgroundTransparency", 0 },
            { barStroke, "Transparency", 0 },
            { fill, "BackgroundTransparency", 0 },
            { status, "TextTransparency", 0 },
        }

        local function fade(list, time, hide)
            for _, item in ipairs(list) do
                local target = hide and 1 or item[3]
                TweenService:Create(item[1], TweenInfo.new(time), { [item[2]] = target }):Play()
            end
        end

        -- entrada
        TweenService:Create(overlay, TweenInfo.new(0.35), { BackgroundTransparency = 0.2 }):Play()
        fade(visible, 0.35, false)
        task.wait(0.4)

        -- moldura pulsando
        TweenService:Create(ringStroke,
            TweenInfo.new(0.7, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true),
            { Thickness = 4.5 }):Play()

        -- título digitando
        local text = "KILLUA HUB"
        for i = 1, #text do
            title.Text = string.sub(text, 1, i)
            task.wait(0.07)
        end
        TweenService:Create(sub, TweenInfo.new(0.4), { TextTransparency = 0 }):Play()

        -- barra de carregamento (a barra dura 1.5 s; os textos somam 1.65 s)
        TweenService:Create(fill,
            TweenInfo.new(1.5, Enum.EasingStyle.Quad, Enum.EasingDirection.InOut),
            { Size = UDim2.fromScale(1, 1) }):Play()
        for _, step in ipairs({ "Carregando módulos...", "Preparando menu...", "Quase lá..." }) do
            status.Text = step
            task.wait(0.55)
        end

        status.Text = "Pronto!"
        status.TextColor3 = NEON
        task.wait(0.35)

        -- saída
        fade(visible, 0.5, true)
        TweenService:Create(sub, TweenInfo.new(0.5), { TextTransparency = 1 }):Play()
        TweenService:Create(overlay, TweenInfo.new(0.5), { BackgroundTransparency = 1 }):Play()
        task.wait(0.6)
        gui:Destroy()
    end

    -- roda em outra thread; se travar ou der erro, o hub abre mesmo assim
    local done = false
    task.spawn(function()
        pcall(runIntro)
        done = true
    end)

    local t0 = os.clock()
    while not done and os.clock() - t0 < 6 do
        task.wait(0.05)
    end
    if introGui then
        pcall(function() introGui:Destroy() end)
    end
end

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local CoreGui = game:GetService("CoreGui")

local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- limpa execução anterior
local env = (getgenv and getgenv()) or _G
if env.KilluaHubCleanup then
    pcall(env.KilluaHubCleanup)
end

-- token da execução atual (o hook antigo para de agir quando o token muda)
local token = {}
env.KilluaAimToken = token

----------------------------------------------------------------
-- ESTADO
----------------------------------------------------------------
local State = {
    ESP = false,
    ESPLine = false,
    ESPBox = false,
    ESPName = false,
    Aimbot = false,
    Autoshoot = false,
    Fly = false,
    FlySpeed = 25,
    FlyMin = 5,
    FlyMax = 50,
    FlyStep = 5,
    AutoReload = false,
    InfJump = false,
    Noclip = false,
    Speed = false,
    SpeedValue = 32,
    MinSpeed = 16,
    MaxSpeed = 120,
    SpeedStep = 4,
    SwapWeapons = false,
    SwapDelay = 0.25,
    SwapSelected = {}, -- [nome da arma] = true; vazio = usa todas
    FOV = 120,
    MinFOV = 30,
    MaxFOV = 400,
    Step = 10,
    Smoothing = 0, -- 0 = instantâneo; 1 = bem suave
    AimDist = 150,
    AimDistMin = 25,
    AimDistMax = 1000,
    AimDistStep = 25,
    TargetPart = "Head", -- Head, HumanoidRootPart, Torso, Random
    AimMode = "FOV", -- FOV ou Distance
    Predict = true,
    Lead = 0.06,
    TeamCheck = true,
    WallCheck = true,
    IgnoreDowned = true,
    FriendCheck = true,
    ForceFieldCheck = true,
    HostileCheck = false,
    TrespassCheck = false,
    TargetTeams = { Inmates = false, Guards = true, Criminals = true },
    TargetOnPlayer = {},
    IgnoreTargets = {},
    HitChance = 100,
    Method = "Raycast",
    FOVEnabled = true,
    FOVThickness = 2,
}

local connections = {}
local espObjects = {}

local function track(conn)
    table.insert(connections, conn)
    return conn
end

----------------------------------------------------------------
-- GUI BASE
----------------------------------------------------------------
local gui = Instance.new("ScreenGui")
gui.Name = "KilluaHub"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.DisplayOrder = 999

local okParent = pcall(function()
    gui.Parent = (gethui and gethui()) or LocalPlayer:WaitForChild("PlayerGui")
end)
if not okParent or not gui.Parent then
    gui.Parent = CoreGui
end

----------------------------------------------------------------
-- FOV CIRCLE (segue o mouse; no touch fica no centro)
----------------------------------------------------------------
local fovCircle = Instance.new("Frame")
fovCircle.Name = "FOV"
fovCircle.AnchorPoint = Vector2.new(0.5, 0.5)
fovCircle.Position = UDim2.fromScale(0.5, 0.5)
fovCircle.Size = UDim2.fromOffset(State.FOV * 2, State.FOV * 2)
fovCircle.BackgroundTransparency = 1
fovCircle.Visible = false
fovCircle.Parent = gui

local fovCorner = Instance.new("UICorner")
fovCorner.CornerRadius = UDim.new(1, 0)
fovCorner.Parent = fovCircle

local fovStroke = Instance.new("UIStroke")
fovStroke.Color = Color3.fromRGB(0, 255, 80)
fovStroke.Thickness = 2
fovStroke.Parent = fovCircle

local function updateFOVCircle()
    fovCircle.Size = UDim2.fromOffset(State.FOV * 2, State.FOV * 2)
end

-- centro da mira na tela: mouse (PC) ou centro (touch)
local function getAimCenter()
    if UserInputService:GetLastInputType() == Enum.UserInputType.Touch then
        local vp = workspace.CurrentCamera.ViewportSize
        return Vector2.new(vp.X / 2, vp.Y / 2)
    end
    return UserInputService:GetMouseLocation()
end

----------------------------------------------------------------
-- ESP (Linha / Caixa / Nick) — versão leve
----------------------------------------------------------------
local function removeESP(player)
    local obj = espObjects[player]
    if obj then
        pcall(function() obj.box:Destroy() end)
        pcall(function() obj.name:Destroy() end)
        pcall(function() obj.line:Destroy() end)
        espObjects[player] = nil
    end
end

local function createESP(player)
    if player == LocalPlayer then return end
    local char = player.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    local head = char:FindFirstChild("Head")
    if not root or not head then return end

    local hum = char:FindFirstChildOfClass("Humanoid")
    if hum and hum.Health <= 0 then
        removeESP(player)
        return
    end

    removeESP(player)
    local color = player.TeamColor.Color

    local box = Instance.new("BillboardGui")
    box.Size = UDim2.new(4, 0, 5.6, 0)
    box.AlwaysOnTop = true
    box.MaxDistance = 1500
    box.Adornee = root
    box.Enabled = State.ESP and State.ESPBox
    box.Parent = gui

    local boxFrame = Instance.new("Frame")
    boxFrame.Size = UDim2.fromScale(1, 1)
    boxFrame.BackgroundTransparency = 1
    boxFrame.BorderSizePixel = 0
    boxFrame.Parent = box

    local boxStroke = Instance.new("UIStroke")
    boxStroke.Color = color
    boxStroke.Thickness = 1.5
    boxStroke.Parent = boxFrame

    local nameGui = Instance.new("BillboardGui")
    nameGui.Size = UDim2.fromOffset(90, 14)
    nameGui.StudsOffset = Vector3.new(0, 2.2, 0)
    nameGui.AlwaysOnTop = true
    nameGui.MaxDistance = 800
    nameGui.Adornee = head
    nameGui.Enabled = State.ESP and State.ESPName
    nameGui.Parent = gui

    local label = Instance.new("TextLabel")
    label.Size = UDim2.fromScale(1, 1)
    label.BackgroundTransparency = 1
    label.Font = Enum.Font.GothamBold
    label.TextSize = 8
    label.TextColor3 = color
    label.TextStrokeTransparency = 0.5
    label.Text = player.Name
    label.Parent = nameGui

    local line = Instance.new("Frame")
    line.AnchorPoint = Vector2.new(0.5, 0.5)
    line.BackgroundColor3 = color
    line.BorderSizePixel = 0
    line.Size = UDim2.fromOffset(0, 1.5)
    line.Visible = false
    line.Parent = gui

    espObjects[player] = {
        char = char,
        root = root,
        hum = hum,
        color = color,
        text = player.Name,
        box = box,
        boxStroke = boxStroke,
        name = nameGui,
        label = label,
        line = line,
    }

    if hum then
        hum.Died:Connect(function()
            removeESP(player)
        end)
    end
end

local function syncESP()
    if not State.ESP then return end
    for player in pairs(espObjects) do
        if not player.Parent then removeESP(player) end
    end
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            local obj = espObjects[player]
            local char = player.Character
            if char and (not obj or obj.char ~= char) then
                createESP(player)
            elseif not char and obj then
                removeESP(player)
            end
        end
    end
end

local function clearAllESP()
    for player in pairs(espObjects) do
        removeESP(player)
    end
end

local function applyESPOptions()
    for _, obj in pairs(espObjects) do
        obj.box.Enabled = State.ESP and State.ESPBox
        obj.name.Enabled = State.ESP and State.ESPName
        if not (State.ESP and State.ESPLine) then
            obj.line.Visible = false
        end
    end
end

local function hookPlayer(player)
    if player == LocalPlayer then return end
    track(player.CharacterAdded:Connect(function(char)
        task.spawn(function()
            if not char:WaitForChild("HumanoidRootPart", 5) then return end
            if not char:WaitForChild("Head", 5) then return end
            if State.ESP and player.Character == char then
                createESP(player)
            end
        end)
    end))
    track(player.CharacterRemoving:Connect(function()
        removeESP(player)
    end))
end

for _, player in ipairs(Players:GetPlayers()) do
    hookPlayer(player)
end
track(Players.PlayerAdded:Connect(hookPlayer))
track(Players.PlayerRemoving:Connect(removeESP))

local slowAccum, syncAccum = 0, 0
track(RunService.Heartbeat:Connect(function(dt)
    if not State.ESP then return end

    syncAccum += dt
    if syncAccum >= 2 then
        syncAccum = 0
        syncESP()
    end

    slowAccum += dt
    if slowAccum < 0.5 then return end
    slowAccum = 0

    local myChar = LocalPlayer.Character
    local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")

    for player, obj in pairs(espObjects) do
        local deadHum = obj.hum
        if deadHum and deadHum.Health <= 0 then
            removeESP(player)
            continue
        end

        local color = player.TeamColor.Color
        if color ~= obj.color then
            obj.color = color
            obj.label.TextColor3 = color
            obj.boxStroke.Color = color
            obj.line.BackgroundColor3 = color
        end

        if State.ESPName and myRoot and obj.root.Parent then
            local hum = obj.hum
            if not hum or not hum.Parent then
                hum = obj.char:FindFirstChildOfClass("Humanoid")
                obj.hum = hum
            end
            if hum then
                local dist = math.floor((obj.root.Position - myRoot.Position).Magnitude)
                local text = string.format("%s [%dm] %d HP", player.Name, dist, math.floor(hum.Health))
                if text ~= obj.text then
                    obj.text = text
                    obj.label.Text = text
                end
            end
        end
    end
end))

track(RunService.RenderStepped:Connect(function()
    if not (State.ESP and State.ESPLine) then return end
    local cam = workspace.CurrentCamera
    if not cam then return end
    local vp = cam.ViewportSize
    local origin = Vector2.new(vp.X / 2, vp.Y)

    for _, obj in pairs(espObjects) do
        local root = obj.root
        local shown = false
        if root.Parent then
            local pos = cam:WorldToViewportPoint(root.Position)
            if pos.Z > 0 then
                local target = Vector2.new(pos.X, pos.Y)
                local delta = target - origin
                local mid = (target + origin) / 2
                obj.line.Size = UDim2.fromOffset(delta.Magnitude, 1.5)
                obj.line.Position = UDim2.fromOffset(mid.X, mid.Y)
                obj.line.Rotation = math.deg(math.atan2(delta.Y, delta.X))
                shown = true
            end
        end
        if obj.line.Visible ~= shown then
            obj.line.Visible = shown
        end
    end
end))

----------------------------------------------------------------
-- SILENT AIM (seleção de alvo + FOV + hook do raycast)
----------------------------------------------------------------
local currentTarget = nil          -- parte do alvo atual
local smoothedTargetPosition = nil -- ponto de mira suavizado
local MaxSmoothTime = 1.5

local ownRay = false -- true enquanto o PRÓPRIO script faz raycast (o hook ignora)

local function ownRaycast(origin, direction, params)
    ownRay = true
    local ok, result = pcall(workspace.Raycast, workspace, origin, direction, params)
    ownRay = false
    if ok then return result end
    return nil
end

local function notify(text)
    pcall(function()
        game:GetService("StarterGui"):SetCore("SendNotification", {
            Title = "Killua Hub",
            Text = text,
            Duration = 7,
        })
    end)
end

local wallParams = RaycastParams.new()
wallParams.FilterType = Enum.RaycastFilterType.Exclude

-- WALL CHECK (do Precision Hub): raycast do alvo até você, ignorando os dois personagens.
-- Se algo estiver no caminho, o alvo é descartado.
local function isVisible(part, char)
    if not char then return false end

    local targetHRP = char:FindFirstChild("HumanoidRootPart")
    local localChar = LocalPlayer.Character
    local localHRP = localChar and localChar:FindFirstChild("HumanoidRootPart")
    if not targetHRP or not localHRP then return false end

    local origin = targetHRP.Position
    local direction = localHRP.Position - origin

    wallParams.FilterDescendantsInstances = { localChar, char }
    local result = ownRaycast(origin, direction, wallParams)
    return result == nil
end

local function matchesList(list, plr)
    local n = string.lower(plr.Name)
    for _, name in ipairs(list) do
        if string.lower(name) == n then return true end
    end
    return false
end

local friendCache = {}
local function isFriend(plr)
    local cached = friendCache[plr.UserId]
    if cached ~= nil then return cached end
    local ok, res = pcall(function() return LocalPlayer:IsFriendsWith(plr.UserId) end)
    friendCache[plr.UserId] = ok and res or false
    return friendCache[plr.UserId]
end

local function isValidTarget(plr)
    if not plr or plr == LocalPlayer then return false end
    local char = plr.Character
    if not char then return false end

    local hum = char:FindFirstChildOfClass("Humanoid")
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hum or hum.Health <= 0 or not hrp then return false end

    if State.FriendCheck and isFriend(plr) then return false end

    if State.TeamCheck and plr.Team ~= nil and plr.Team == LocalPlayer.Team then
        return false
    end

    if #State.IgnoreTargets > 0 and matchesList(State.IgnoreTargets, plr) then
        return false
    end

    if plr.Team ~= nil and State.TargetTeams[plr.Team.Name] == false then
        return false
    end

    if State.HostileCheck or State.TrespassCheck then
        local localTeam = LocalPlayer.Team and LocalPlayer.Team.Name
        local targetTeam = plr.Team and plr.Team.Name
        if (localTeam == "Guards" or localTeam == "Criminals") and targetTeam == "Inmates" then
            local hostile = char:GetAttribute("Hostile")
            local trespass = char:GetAttribute("Trespassing")
            if State.HostileCheck and State.TrespassCheck then
                if not hostile and not trespass then return false end
            elseif State.HostileCheck then
                if not hostile then return false end
            elseif State.TrespassCheck then
                if not trespass then return false end
            end
        end
    end

    if State.ForceFieldCheck and char:FindFirstChildOfClass("ForceField") then
        return false
    end

    -- ignora quem está caído (derrubado, ragdoll ou sem controle)
    if State.IgnoreDowned then
        local st = hum:GetState()
        if hum.PlatformStand
            or st == Enum.HumanoidStateType.FallingDown
            or st == Enum.HumanoidStateType.Ragdoll
            or st == Enum.HumanoidStateType.Physics then
            return false
        end
    end

    return true
end

local RandomPartNames = { "Head", "Torso", "Left Arm", "Right Arm", "Left Leg", "Right Leg", "HumanoidRootPart" }
local CurrentRandomPart = "HumanoidRootPart"

task.spawn(function()
    while env.KilluaAimToken == token do
        if State.TargetPart == "Random" then
            CurrentRandomPart = RandomPartNames[math.random(1, #RandomPartNames)]
        end
        task.wait(0.5)
    end
end)

local function getAimPart(char)
    local name = State.TargetPart == "Random" and CurrentRandomPart or State.TargetPart
    return char:FindFirstChild(name)
        or (name == "Torso" and char:FindFirstChild("UpperTorso"))
        or char:FindFirstChild("HumanoidRootPart")
end

local function onScreenInfo(part, center)
    local sp, on = Camera:WorldToViewportPoint(part.Position)
    return on, (Vector2.new(sp.X, sp.Y) - center).Magnitude
end

-- escolhe o alvo conforme o modo (FOV / Distância) ou a lista de alvos fixos
local function getClosestTarget()
    local localRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
    if not localRoot then return nil end

    Camera = workspace.CurrentCamera
    local center = getAimCenter()
    local onlyList = #State.TargetOnPlayer > 0

    local best, bestScore = nil, math.huge
    for _, plr in ipairs(Players:GetPlayers()) do
        if (not onlyList or matchesList(State.TargetOnPlayer, plr)) and isValidTarget(plr) then
            local char = plr.Character
            local part = getAimPart(char)
            if part then
                local worldDist = (part.Position - localRoot.Position).Magnitude
                if worldDist <= State.AimDist then
                    local score = nil
                    if onlyList then
                        local on, d = onScreenInfo(part, center)
                        if on then score = d end
                    elseif State.AimMode == "Distance" then
                        score = worldDist
                    else
                        local on, d = onScreenInfo(part, center)
                        if on and d <= State.FOV then score = worldDist end
                    end

                    if score and score < bestScore then
                        if not State.WallCheck or isVisible(part, char) then
                            best, bestScore = part, score
                        end
                    end
                end
            end
        end
    end
    return best
end

-- loop de seleção de alvo
task.spawn(function()
    while env.KilluaAimToken == token do
        if State.Aimbot then
            local ok, res = pcall(getClosestTarget)
            currentTarget = ok and res or nil
        else
            currentTarget = nil
        end
        task.wait(0.1)
    end
end)

-- FOV + ponto de mira suavizado (com previsão de movimento)
track(RunService.RenderStepped:Connect(function(dt)
    fovCircle.Visible = State.Aimbot and State.FOVEnabled
    if State.Aimbot then
        local c = getAimCenter()
        fovCircle.Position = UDim2.fromOffset(c.X, c.Y)
    end

    if State.Aimbot and currentTarget and currentTarget.Parent then
        local goal = currentTarget.Position
        if State.Predict then
            local root = currentTarget.Parent:FindFirstChild("HumanoidRootPart")
            if root then
                goal += root.AssemblyLinearVelocity * State.Lead
            end
        end
        if not smoothedTargetPosition then
            smoothedTargetPosition = goal
        else
            local tau = State.Smoothing * MaxSmoothTime
            local alpha = 1
            if tau > 0.0001 then
                alpha = 1 - math.exp(-dt / tau)
            end
            smoothedTargetPosition = smoothedTargetPosition:Lerp(goal, alpha)
        end
    else
        smoothedTargetPosition = nil
    end
end))

-- ---------- hook do raycast ----------
local function calculateChance(percentage)
    return math.random() * 100 <= percentage
end

-- direção nova: aponta pro alvo com um leve espalhamento dentro da parte
local function getSpreadDirection(origin, originalDirection, hitPart)
    if typeof(hitPart) ~= "Instance" or not hitPart.Parent then
        return originalDirection
    end

    local originalDistance = originalDirection.Magnitude
    if originalDistance == 0 then originalDistance = 1000 end

    local size = hitPart.Size
    local offset = Vector3.new(
        (math.random() - 0.5) * (size.X + 2) * 0.2,
        (math.random() - 0.5) * (size.Y + 2) * 0.2,
        (math.random() - 0.5) * (size.Z + 2) * 0.2
    )
    if offset.Magnitude == 0 then
        offset = Vector3.new(0.1, 0.1, 0.1)
    end

    local base = smoothedTargetPosition or hitPart.Position
    local newDirection = (base + offset) - origin
    local newDistance = newDirection.Magnitude
    if newDistance == 0 then
        return originalDirection
    end

    return newDirection.Unit * math.max(originalDistance, newDistance)
end

local function getRedirectedDirection(origin, originalDirection)
    if currentTarget and currentTarget.Parent then
        return getSpreadDirection(origin, originalDirection, currentTarget)
    end
    return nil
end

local function tryGetOriginDirection(method, args)
    if method == "FindPartOnRayWithIgnoreList" or method == "FindPartOnRayWithWhitelist"
        or method == "FindPartOnRay" or method == "findPartOnRay" then
        local ray = args[2]
        if typeof(ray) == "Ray" then
            return ray.Origin, ray.Direction
        end
    elseif method == "Raycast" then
        local o, d = args[2], args[3]
        if typeof(o) == "Vector3" and typeof(d) == "Vector3" then
            return o, d
        end
    end
    return nil, nil
end

-- só mexe em raycast que veio do SEU tiro (ignora câmera, etc.)
local function isLocalPlayerShooting(args, method, origin, direction)
    local localChar = LocalPlayer.Character
    if not localChar then return false end

    local cam = workspace.CurrentCamera
    local rayLength = direction and direction.Magnitude or 0

    if origin and (origin - cam.CFrame.Position).Magnitude <= 2 then
        if rayLength < 30 then
            return false
        end
    end

    local ignoreList = nil
    if method == "Raycast" then
        local params = args[4]
        if typeof(params) == "RaycastParams" then
            ignoreList = params.FilterDescendantsInstances
        end
    elseif method == "FindPartOnRayWithIgnoreList" then
        if typeof(args[3]) == "table" then ignoreList = args[3] end
    elseif method == "FindPartOnRay" or method == "findPartOnRay" then
        if typeof(args[3]) == "table" then
            ignoreList = args[3]
        elseif typeof(args[4]) == "table" then
            ignoreList = args[4]
        end
    end

    if ignoreList then
        for _, inst in next, ignoreList do
            if inst == localChar then
                return true
            end
        end
    end

    if origin and (origin - cam.CFrame.Position).Magnitude <= 2 then
        return true
    end

    return false
end

local oldNamecall
local namecallHook = (newcclosure or function(f) return f end)(function(...)
        local method = getnamecallmethod()
        local self = ...

        if ownRay or env.KilluaAimToken ~= token or not State.Aimbot
            or self ~= workspace or (checkcaller and checkcaller()) then
            return oldNamecall(...)
        end

        if string.lower(method) ~= string.lower(State.Method) then
            return oldNamecall(...)
        end

        local args = table.pack(...)
        local origin, direction = tryGetOriginDirection(method, args)

        if origin and direction and isLocalPlayerShooting(args, method, origin, direction)
            and calculateChance(State.HitChance) then
            local newDir = getRedirectedDirection(origin, direction)
            if newDir then
                if method == "Raycast" then
                    args[3] = newDir
                else
                    args[2] = Ray.new(origin, newDir)
                end
            end
        end

        return oldNamecall(table.unpack(args, 1, args.n))
end)

-- instala o hook (hookmetamethod, ou getrawmetatable como alternativa)
local hookInstalled = false
if getnamecallmethod then
    pcall(function()
        if hookmetamethod then
            oldNamecall = hookmetamethod(game, "__namecall", namecallHook)
        elseif getrawmetatable and setreadonly then
            local mt = getrawmetatable(game)
            oldNamecall = mt.__namecall
            setreadonly(mt, false)
            mt.__namecall = namecallHook
            setreadonly(mt, true)
        end
    end)
    hookInstalled = oldNamecall ~= nil
end

if not hookInstalled then
    notify("Este executor não suporta o hook do Silent Aim. O Autoshoot ainda mira sozinho.")
end

----------------------------------------------------------------
-- AUTOSHOOT (atira sozinho quando há alvo dentro do FOV)
----------------------------------------------------------------
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local shootRemote = nil
local AutoShootGunTracers = nil

task.spawn(function()
    pcall(function()
        local gunRemotes = ReplicatedStorage:WaitForChild("GunRemotes", 10)
        shootRemote = gunRemotes and gunRemotes:WaitForChild("ShootEvent", 10)
    end)
    pcall(function()
        local sharedModules = ReplicatedStorage:WaitForChild("SharedModules", 10)
        local tracersModule = sharedModules and sharedModules:WaitForChild("GunTracers", 10)
        if tracersModule then
            AutoShootGunTracers = require(tracersModule)
        end
    end)
end)

local function getEquippedWeapon()
    local char = LocalPlayer.Character
    if not char then return nil end
    for _, child in ipairs(char:GetChildren()) do
        if child:IsA("Tool") then
            return child
        end
    end
    return nil
end

local autoShootParams = RaycastParams.new()
autoShootParams.FilterType = Enum.RaycastFilterType.Exclude
pcall(function() autoShootParams.CollisionGroup = "ClientBullet" end)

local lastAutoShotByWeapon = {}

-- atualiza o contador de munição na HUD do jogo
local function updateAmmoLabel(weapon, currentAmmo)
    pcall(function()
        local gunFrame = LocalPlayer.PlayerGui.Home.hud.BottomRightFrame.GunFrame
        local bulletsLabel = gunFrame:FindFirstChild("BulletsLabel")
        if not bulletsLabel then return end

        if weapon:GetAttribute("Behavior") == "Sniper" then
            local stored = weapon:GetAttribute("StoredAmmo") or 0
            bulletsLabel.Text = currentAmmo .. " | " .. stored
        else
            local maxAmmo = weapon:GetAttribute("MaxAmmo") or currentAmmo
            bulletsLabel.Text = currentAmmo .. "/" .. maxAmmo
        end
    end)
end

-- um projétil (com a dispersão da arma)
local function castPelletRay(weapon, origin, aimPoint, spreadRadius)
    local roll = math.random()
    local behavior = weapon:GetAttribute("Behavior")
    if behavior == "Sniper" or behavior == "Shotgun" then
        roll = math.sqrt(roll)
    end

    local range = weapon:GetAttribute("Range") or 1000
    local lookCFrame = CFrame.new(origin, aimPoint)
    local rollAngle = 360 - 720 * math.random()
    local direction = (lookCFrame * CFrame.Angles(0, 0, math.rad(rollAngle))
        * CFrame.Angles(0, roll * spreadRadius, 0)).LookVector * range

    local result = ownRaycast(origin, direction, autoShootParams)
    local hitInstance = result and result.Instance or nil
    local hitPosition = result and result.Position or (origin + direction)
    return hitInstance, hitPosition
end

local function performAutoShot(weapon)
    if not weapon or not shootRemote then return end
    if not currentTarget or not currentTarget.Parent then return end

    local behavior = weapon:GetAttribute("Behavior")
    local reloadSession = weapon:GetAttribute("Local_ReloadSession") or 0
    local currentAmmo = weapon:GetAttribute("Local_CurrentAmmo") or 0

    if reloadSession ~= 0 then return end
    if currentAmmo <= 0 then return end

    local char = LocalPlayer.Character
    local head = char and char:FindFirstChild("Head")
    if not head then return end

    local origin = head.Position
    autoShootParams.FilterDescendantsInstances = { char }

    local aimPoint = currentTarget.Position
    local redirected = getRedirectedDirection(origin, aimPoint - origin)
    if redirected then
        aimPoint = origin + redirected
    end

    local projectileCount = weapon:GetAttribute("ProjectileCount") or 1
    local spreadRadius = weapon:GetAttribute("SpreadRadius") or 0

    local muzzle = weapon:FindFirstChild("Muzzle")
    local muzzlePos = muzzle and muzzle.Position or origin

    local bulletData = {}
    for _ = 1, projectileCount do
        local hitInstance, hitPosition = castPelletRay(weapon, origin, aimPoint, spreadRadius)
        table.insert(bulletData, { origin, hitPosition, hitInstance })

        if AutoShootGunTracers then
            pcall(function()
                if behavior == "Sniper" then
                    AutoShootGunTracers.createSniper(muzzlePos, hitPosition)
                elseif behavior == "Taser" then
                    AutoShootGunTracers.createTaser(muzzlePos, hitPosition)
                else
                    AutoShootGunTracers.createBullet(muzzlePos, hitPosition)
                end
            end)
        end
    end

    pcall(function() shootRemote:FireServer(bulletData) end)

    local newAmmo = currentAmmo - 1
    weapon:SetAttribute("Local_CurrentAmmo", newAmmo)
    updateAmmoLabel(weapon, newAmmo)

    -- som e clarão do tiro
    pcall(function()
        local handle = weapon:FindFirstChild("Handle")
        if not handle then return end

        local shootSound = handle:FindFirstChild("ShootSound")
        if shootSound then
            local cloned = shootSound:Clone()
            cloned.Parent = handle
            cloned:Play()
            game:GetService("Debris"):AddItem(cloned, 5)
        end

        local flare = handle:FindFirstChild("Flare")
        if flare then
            flare.Enabled = true
            task.delay(0.05, function()
                if flare then flare.Enabled = false end
            end)
        end
    end)
end

track(RunService.Heartbeat:Connect(function()
    if not shootRemote then return end
    if not State.Aimbot or not State.Autoshoot then return end
    if not currentTarget or not currentTarget.Parent then return end

    local char = LocalPlayer.Character
    local myHumanoid = char and char:FindFirstChildOfClass("Humanoid")
    if not myHumanoid or myHumanoid.Health <= 0 then return end

    local weapon = getEquippedWeapon()
    if not weapon then return end

    local fireRate = weapon:GetAttribute("FireRate") or 0.1
    if not weapon:GetAttribute("AutoFire") then
        fireRate = fireRate * 1.5
    end
    if weapon.Name == "Remington 870" then
        fireRate = 0.45
    end

    local lastShotTime = lastAutoShotByWeapon[weapon.Name] or 0
    if (tick() - lastShotTime) < fireRate then return end
    lastAutoShotByWeapon[weapon.Name] = tick()

    performAutoShot(weapon)
end))

----------------------------------------------------------------
-- AUTO RELOAD (recarrega sozinho quando a munição acaba)
----------------------------------------------------------------
local reloadWeaponNames = { "AK-47", "Remington 870", "M9", "M700", "M4A1", "FAL", "MP5", "Revolver" }
local FuncReloadRemote = nil

task.spawn(function()
    pcall(function()
        local gunRemotes = ReplicatedStorage:WaitForChild("GunRemotes", 10)
        FuncReloadRemote = gunRemotes and gunRemotes:WaitForChild("FuncReload", 10)
    end)
end)

local autoReloadInProgress = {}

local function performAutoReload(weapon)
    if not weapon or not FuncReloadRemote then return end
    if autoReloadInProgress[weapon] then return end

    local currentReloadSession = weapon:GetAttribute("Local_ReloadSession") or 0
    if currentReloadSession ~= 0 then return end

    local behavior = weapon:GetAttribute("Behavior")
    local storedAmmo = weapon:GetAttribute("StoredAmmo")

    -- sniper sem munição reserva não recarrega
    if behavior == "Sniper" and storedAmmo and storedAmmo <= 0 then
        return
    end

    autoReloadInProgress[weapon] = true

    local reloadTime = weapon:GetAttribute("ReloadTime") or 1
    local session = tick()
    weapon:SetAttribute("Local_ReloadSession", session)

    task.spawn(function()
        pcall(function() FuncReloadRemote:InvokeServer() end)
    end)

    task.delay(reloadTime, function()
        if weapon:GetAttribute("Local_ReloadSession") == session then
            if behavior == "Sniper" then
                local currentAmmo = weapon:GetAttribute("Local_CurrentAmmo") or 0
                local maxAmmo = weapon:GetAttribute("MaxAmmo") or 1
                if currentAmmo < maxAmmo then
                    weapon:SetAttribute("Local_CurrentAmmo", 1)
                    updateAmmoLabel(weapon, 1)
                end
            else
                local maxAmmo = weapon:GetAttribute("MaxAmmo") or 0
                weapon:SetAttribute("Local_CurrentAmmo", maxAmmo)
                updateAmmoLabel(weapon, maxAmmo)
            end
            weapon:SetAttribute("Local_ReloadSession", 0)
        end
        autoReloadInProgress[weapon] = nil
    end)
end

track(RunService.Heartbeat:Connect(function()
    if not State.AutoReload then return end

    local weapon = getEquippedWeapon()
    if not weapon then return end
    if not table.find(reloadWeaponNames, weapon.Name) then return end

    local currentAmmo = weapon:GetAttribute("Local_CurrentAmmo") or 0
    local reloadSession = weapon:GetAttribute("Local_ReloadSession") or 0

    if currentAmmo > 0 or reloadSession ~= 0 then return end

    performAutoReload(weapon)
end))

----------------------------------------------------------------
-- COR DA BALA (troca os tracers do jogo; só você vê)
----------------------------------------------------------------
local CustomBulletColorEnabled = false
local CustomBulletColor = Color3.fromRGB(255, 255, 0)
local restoreTracers = function() end

task.spawn(function()
    pcall(function()
        local sharedModules = ReplicatedStorage:WaitForChild("SharedModules", 10)
        local tracersModule = sharedModules and sharedModules:WaitForChild("GunTracers", 10)
        if not tracersModule then return end

        local GunTracers = require(tracersModule)
        local Debris = game:GetService("Debris")
        local TaserFade = TweenInfo.new(0.8, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
        local SniperFade = TweenInfo.new(2.8, Enum.EasingStyle.Quad, Enum.EasingDirection.In)

        local origTaser = GunTracers.createTaser
        local origSniper = GunTracers.createSniper
        local origBullet = GunTracers.createBullet

        local function drawTracer(p1, p2, thickness, life, fadeInfo, withLight)
            local dist = (p1 - p2).Magnitude
            local part = Instance.new("Part")
            part.Name = "RayPart"
            part.Material = Enum.Material.Neon
            part.Anchored = true
            part.Transparency = 0.5
            part.Size = Vector3.new(thickness, thickness, dist)
            part.CFrame = CFrame.new((p1 + p2) / 2, p2)
            part.CanCollide = false
            part.CanQuery = false
            part.CanTouch = false
            part.Color = CustomBulletColor
            Debris:AddItem(part, life)

            if withLight then
                local light = Instance.new("SurfaceLight")
                light.Color = CustomBulletColor
                light.Range = 7
                light.Face = Enum.NormalId.Bottom
                light.Brightness = 5
                light.Angle = 180
                light.Parent = part
                if fadeInfo then
                    TweenService:Create(light, fadeInfo, { Brightness = 0 }):Play()
                end
            end

            if fadeInfo then
                TweenService:Create(part, fadeInfo, { Transparency = 1 }):Play()
            end

            part.Parent = workspace.CurrentCamera
        end

        GunTracers.createTaser = function(a, b, ...)
            if not CustomBulletColorEnabled then return origTaser(a, b, ...) end
            drawTracer(a, b, 0.2, 2, TaserFade, true)
        end
        GunTracers.createSniper = function(a, b, ...)
            if not CustomBulletColorEnabled then return origSniper(a, b, ...) end
            drawTracer(a, b, 0.17, 4, SniperFade, false)
        end
        GunTracers.createBullet = function(a, b, ...)
            if not CustomBulletColorEnabled then return origBullet(a, b, ...) end
            drawTracer(a, b, 0.1, 0.05, nil, false)
        end

        restoreTracers = function()
            GunTracers.createTaser = origTaser
            GunTracers.createSniper = origSniper
            GunTracers.createBullet = origBullet
        end
    end)
end)

----------------------------------------------------------------
-- NOCLIP (só paredes: o chão continua sólido)
----------------------------------------------------------------
local charOriginal = {}
local worldOriginal = {}

local noclipParams = OverlapParams.new()
noclipParams.FilterType = Enum.RaycastFilterType.Exclude

local floorParams = RaycastParams.new()
floorParams.FilterType = Enum.RaycastFilterType.Exclude

local function partRange(p)
    local cf, size = p.CFrame, p.Size
    local r = (math.abs(cf.RightVector.Y) * size.X
        + math.abs(cf.UpVector.Y) * size.Y
        + math.abs(cf.LookVector.Y) * size.Z) / 2
    return cf.Position.Y - r, cf.Position.Y + r
end

local function floorUnder(origin, char)
    local ignore = { char }
    for _ = 1, 5 do
        floorParams.FilterDescendantsInstances = ignore
        local hit = ownRaycast(origin, Vector3.new(0, -14, 0), floorParams)
        if not hit then return nil end
        local inst = hit.Instance
        if inst.CanCollide or worldOriginal[inst] then
            return inst
        end
        table.insert(ignore, inst)
    end
    return nil
end

local floorOffsets = {
    Vector3.new(0, 0, 0),
    Vector3.new(1.8, 0, 0), Vector3.new(-1.8, 0, 0),
    Vector3.new(0, 0, 1.8), Vector3.new(0, 0, -1.8),
}

local function applyNoclip()
    local char = LocalPlayer.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    local hum = char:FindFirstChildOfClass("Humanoid")

    for _, part in ipairs(char:GetDescendants()) do
        if part:IsA("BasePart") then
            if charOriginal[part] == nil then
                charOriginal[part] = part.CanCollide
            end
            part.CanCollide = false
        end
    end

    if not root then return end
    local rootPos = root.Position

    local protected = {}
    local origins = {}
    for _, off in ipairs(floorOffsets) do
        table.insert(origins, rootPos + off)
    end
    if hum and hum.MoveDirection.Magnitude > 0 then
        table.insert(origins, rootPos + hum.MoveDirection * 3)
        table.insert(origins, rootPos + hum.MoveDirection * 6)
    end
    for _, origin in ipairs(origins) do
        local floor = floorUnder(origin, char)
        if floor then
            protected[floor] = true
            if worldOriginal[floor] then
                worldOriginal[floor] = nil
                pcall(function() floor.CanCollide = true end)
            end
        end
    end

    noclipParams.FilterDescendantsInstances = { char }
    local ok, nearby = pcall(function()
        return workspace:GetPartBoundsInRadius(rootPos, 7, noclipParams)
    end)
    if not ok or not nearby then return end

    local rootY = rootPos.Y
    for _, p in ipairs(nearby) do
        if p.CanCollide and not protected[p] and not p:IsA("Terrain") then
            local model = p.Parent
            local isCharacter = model and model:FindFirstChildOfClass("Humanoid")
            if not isCharacter then
                local bottom, top = partRange(p)
                if top > rootY - 1.5 and bottom < rootY + 3 then
                    worldOriginal[p] = true
                    p.CanCollide = false
                end
            end
        end
    end
end

local function restoreNoclip()
    for part, original in pairs(charOriginal) do
        if part and part.Parent then
            pcall(function() part.CanCollide = original end)
        end
    end
    charOriginal = {}

    for part in pairs(worldOriginal) do
        if part and part.Parent then
            pcall(function() part.CanCollide = true end)
        end
    end
    worldOriginal = {}
end

track(RunService.Stepped:Connect(function()
    if State.Noclip then applyNoclip() end
end))

track(RunService.Heartbeat:Connect(function()
    if not State.Noclip then return end
    local char = LocalPlayer.Character
    if not char then return end
    for _, part in ipairs(char:GetDescendants()) do
        if part:IsA("BasePart") and part.CanCollide then
            part.CanCollide = false
        end
    end
end))

----------------------------------------------------------------
-- PULO INFINITO
----------------------------------------------------------------
track(UserInputService.JumpRequest:Connect(function()
    if not State.InfJump then return end
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if hum and hum.Health > 0 then
        hum:ChangeState(Enum.HumanoidStateType.Jumping)
    end
end))

----------------------------------------------------------------
-- TROCAR ARMAS
----------------------------------------------------------------
local swapAccum = 0
local swapIndex = 0

local function getWeapons()
    local list = {}
    local backpack = LocalPlayer:FindFirstChildOfClass("Backpack")
    if backpack then
        for _, t in ipairs(backpack:GetChildren()) do
            if t:IsA("Tool") then table.insert(list, t) end
        end
    end
    local char = LocalPlayer.Character
    if char then
        for _, t in ipairs(char:GetChildren()) do
            if t:IsA("Tool") then table.insert(list, t) end
        end
    end
    table.sort(list, function(a, b) return a.Name < b.Name end)
    return list
end

track(RunService.Heartbeat:Connect(function(dt)
    if not State.SwapWeapons then return end
    swapAccum += dt
    if swapAccum < State.SwapDelay then return end
    swapAccum = 0

    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health <= 0 then return end

    local weapons = getWeapons()
    if next(State.SwapSelected) ~= nil then
        local filtered = {}
        for _, t in ipairs(weapons) do
            if State.SwapSelected[t.Name] then table.insert(filtered, t) end
        end
        weapons = filtered
    end
    if #weapons == 0 then return end

    swapIndex = (swapIndex % #weapons) + 1
    pcall(function() hum:EquipTool(weapons[swapIndex]) end)
end))

----------------------------------------------------------------
-- SPEED
----------------------------------------------------------------
local originalSpeed = 16

local function getHumanoid()
    local char = LocalPlayer.Character
    return char and char:FindFirstChildOfClass("Humanoid")
end

local function restoreSpeed()
    local hum = getHumanoid()
    if hum then hum.WalkSpeed = originalSpeed end
end

track(RunService.Heartbeat:Connect(function()
    if not State.Speed then return end
    local hum = getHumanoid()
    if hum and hum.Health > 0 and hum.WalkSpeed ~= State.SpeedValue then
        hum.WalkSpeed = State.SpeedValue
    end
end))

----------------------------------------------------------------
-- FLY (aba ADMIN)
-- Anda com o joystick/WASD na direção da câmera; Space sobe, Shift/Q desce.
-- No celular a altura vem de para onde a câmera olha.
----------------------------------------------------------------
local flyBV, flyBG = nil, nil

local function stopFly()
    if flyBV then flyBV:Destroy() flyBV = nil end
    if flyBG then flyBG:Destroy() flyBG = nil end
    local hum = getHumanoid()
    if hum then hum.PlatformStand = false end
end

local function startFly()
    stopFly()
    local char = LocalPlayer.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    local hum = getHumanoid()
    if not root or not hum then return end

    flyBV = Instance.new("BodyVelocity")
    flyBV.MaxForce = Vector3.new(9e9, 9e9, 9e9)
    flyBV.Velocity = Vector3.zero
    flyBV.Parent = root

    flyBG = Instance.new("BodyGyro")
    flyBG.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
    flyBG.P = 9e4
    flyBG.CFrame = root.CFrame
    flyBG.Parent = root

    hum.PlatformStand = true
end

track(RunService.Heartbeat:Connect(function()
    if not State.Fly then return end

    local char = LocalPlayer.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    local hum = getHumanoid()
    if not root or not hum or hum.Health <= 0 then return end

    -- recria depois de respawn
    if not flyBV or not flyBG or flyBV.Parent ~= root then
        startFly()
        if not flyBV then return end
    end

    local cam = workspace.CurrentCamera
    local look = cam.CFrame.LookVector
    local face = Vector3.new(look.X, 0, look.Z)
    local md = hum.MoveDirection
    local dir = Vector3.zero

    if md.Magnitude > 0 and face.Magnitude > 0.001 then
        local flat = face.Unit
        local forward = md:Dot(flat)
        dir = look * forward + (md - flat * forward)
    end

    if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
        dir += Vector3.new(0, 1, 0)
    end
    if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) or UserInputService:IsKeyDown(Enum.KeyCode.Q) then
        dir -= Vector3.new(0, 1, 0)
    end
    if dir.Magnitude > 1 then dir = dir.Unit end

    flyBV.Velocity = dir * State.FlySpeed
    if face.Magnitude > 0.001 then
        flyBG.CFrame = CFrame.lookAt(root.Position, root.Position + face)
    end
end))

----------------------------------------------------------------
-- MENU (abas laterais)
----------------------------------------------------------------
local BG = Color3.fromRGB(247, 245, 253)
local ROW = Color3.fromRGB(255, 255, 255)
local ACCENT = Color3.fromRGB(160, 60, 255)
local OFF = Color3.fromRGB(200, 195, 225)
local LINE = Color3.fromRGB(228, 223, 245)
local TEXT = Color3.fromRGB(38, 30, 66)
local MUTED = Color3.fromRGB(132, 124, 165)
local ACCENT_D = Color3.fromRGB(125, 20, 235)
local ACCENT_SOFT = Color3.fromRGB(240, 226, 255)

local WIDTH, HEIGHT, TOP, SIDE = 470, 300, 42, 134

local main = Instance.new("Frame")
main.Name = "Main"
main.Size = UDim2.fromOffset(WIDTH, HEIGHT)
main.Position = UDim2.fromOffset(40, 40)
main.BackgroundColor3 = Color3.new(1, 1, 1)
main.BackgroundTransparency = 0.12
main.BorderSizePixel = 0
main.Active = true
main.Parent = gui
Instance.new("UICorner", main).CornerRadius = UDim.new(0, 14)

local mainStroke = Instance.new("UIStroke")
mainStroke.Color = ACCENT
mainStroke.Thickness = 2
mainStroke.Transparency = 0.15
mainStroke.Parent = main

local mainGrad = Instance.new("UIGradient")
mainGrad.Rotation = 90
mainGrad.Color = ColorSequence.new(BG, Color3.fromRGB(236, 226, 255))
mainGrad.Parent = main

local mainScale = Instance.new("UIScale")
mainScale.Parent = main

local topBar = Instance.new("Frame")
topBar.Name = "TopBar"
topBar.Size = UDim2.new(1, 0, 0, TOP)
topBar.BackgroundColor3 = Color3.new(1, 1, 1)
topBar.BackgroundTransparency = 0.04
topBar.BorderSizePixel = 0
topBar.Active = true
topBar.Parent = main
Instance.new("UICorner", topBar).CornerRadius = UDim.new(0, 14)

local topGrad = Instance.new("UIGradient")
topGrad.Color = ColorSequence.new(Color3.fromRGB(196, 84, 255), Color3.fromRGB(122, 36, 255))
topGrad.Parent = topBar

local topFill = Instance.new("Frame")
topFill.Size = UDim2.new(1, 0, 0.5, 0)
topFill.Position = UDim2.fromScale(0, 0.5)
topFill.BackgroundColor3 = Color3.new(1, 1, 1)
topFill.BackgroundTransparency = 0.04
topFill.BorderSizePixel = 0
topFill.Parent = topBar
local topFillGrad = Instance.new("UIGradient")
topFillGrad.Color = topGrad.Color
topFillGrad.Parent = topFill

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -100, 1, 0)
title.Position = UDim2.fromOffset(14, 0)
title.BackgroundTransparency = 1
title.Font = Enum.Font.GothamBold
title.TextSize = 17
title.TextXAlignment = Enum.TextXAlignment.Left
title.TextColor3 = Color3.new(1, 1, 1)
title.RichText = true
title.Text = 'Killua Hub  <font color="rgb(240,214,255)" size="12">Prison Life</font>'
title.Parent = topBar

local minimizeBtn = Instance.new("TextButton")
minimizeBtn.Size = UDim2.fromOffset(30, 24)
minimizeBtn.Position = UDim2.new(1, -42, 0, 9)
minimizeBtn.BackgroundColor3 = Color3.new(1, 1, 1)
minimizeBtn.BackgroundTransparency = 0.78
minimizeBtn.Font = Enum.Font.GothamBold
minimizeBtn.TextSize = 18
minimizeBtn.TextColor3 = Color3.new(1, 1, 1)
minimizeBtn.Text = "-"
minimizeBtn.Parent = topBar
Instance.new("UICorner", minimizeBtn).CornerRadius = UDim.new(0, 6)

local menuLocked = false

local lockBtn = Instance.new("TextButton")
lockBtn.Name = "LockButton"
lockBtn.Size = UDim2.fromOffset(30, 24)
lockBtn.Position = UDim2.new(1, -78, 0, 9)
lockBtn.BackgroundColor3 = Color3.new(1, 1, 1)
lockBtn.BackgroundTransparency = 0.78
lockBtn.Font = Enum.Font.GothamBold
lockBtn.TextSize = 14
lockBtn.TextColor3 = Color3.new(1, 1, 1)
lockBtn.Text = "🔓"
lockBtn.Parent = topBar
Instance.new("UICorner", lockBtn).CornerRadius = UDim.new(0, 6)

lockBtn.MouseButton1Click:Connect(function()
    menuLocked = not menuLocked
    lockBtn.Text = menuLocked and "🔒" or "🔓"
    lockBtn.BackgroundTransparency = menuLocked and 0.3 or 0.78
end)

local hLine = Instance.new("Frame")
hLine.Size = UDim2.new(1, 0, 0, 1)
hLine.Position = UDim2.fromOffset(0, TOP)
hLine.BackgroundColor3 = LINE
hLine.BorderSizePixel = 0
hLine.Parent = main

local vLine = Instance.new("Frame")
vLine.Size = UDim2.new(0, 1, 1, -(TOP + 1))
vLine.Position = UDim2.fromOffset(SIDE, TOP + 1)
vLine.BackgroundColor3 = LINE
vLine.BorderSizePixel = 0
vLine.Parent = main

local sidebar = Instance.new("ScrollingFrame")
sidebar.Name = "Sidebar"
sidebar.Size = UDim2.new(0, SIDE, 1, -(TOP + 1))
sidebar.Position = UDim2.fromOffset(0, TOP + 1)
sidebar.BackgroundTransparency = 1
sidebar.BorderSizePixel = 0
sidebar.ScrollBarThickness = 2
sidebar.ScrollBarImageColor3 = ACCENT
sidebar.ScrollingDirection = Enum.ScrollingDirection.Y
sidebar.CanvasSize = UDim2.new()
sidebar.AutomaticCanvasSize = Enum.AutomaticSize.Y
sidebar.Parent = main

local sidebarPad = Instance.new("UIPadding")
sidebarPad.PaddingTop = UDim.new(0, 8)
sidebarPad.PaddingLeft = UDim.new(0, 8)
sidebarPad.PaddingRight = UDim.new(0, 8)
sidebarPad.Parent = sidebar

local sidebarLayout = Instance.new("UIListLayout")
sidebarLayout.Padding = UDim.new(0, 4)
sidebarLayout.SortOrder = Enum.SortOrder.LayoutOrder
sidebarLayout.Parent = sidebar

-- registros usados pela aba Conf (salvar/carregar)
local ConfigItems = {}      -- switches: [texto] = { get, set }
local ConfigRefreshers = {} -- atualizam o texto de steppers/botões depois de carregar
local ConfigHooks = {}      -- funções expostas pela aba Conf
local configRegistering = true -- abas criadas com isso ligado entram na configuração

local pages, tabs = {}, {}
local orderCounter = 0
local function nextOrder()
    orderCounter += 1
    return orderCounter
end

local function selectTab(name)
    for n, page in pairs(pages) do
        page.Visible = (n == name)
    end
    for n, t in pairs(tabs) do
        local active = (n == name)
        t.button.BackgroundTransparency = active and 0.1 or 1
        t.label.TextColor3 = active and ACCENT_D or MUTED
        t.label.Font = active and Enum.Font.GothamBold or Enum.Font.GothamMedium
        t.dot.BackgroundColor3 = active and ACCENT or OFF
        t.bar.Visible = active
    end
end

local function createTab(name)
    local button = Instance.new("TextButton")
    button.Name = name
    button.Size = UDim2.new(1, 0, 0, 40)
    button.BackgroundColor3 = ACCENT_SOFT
    button.BackgroundTransparency = 1
    button.AutoButtonColor = false
    button.Text = ""
    -- "Créditos" sempre fica por último, não importa a ordem em que as abas são criadas
    button.LayoutOrder = (name == "Créditos") and 1000000 or nextOrder()
    button.Parent = sidebar
    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 8)

    local dot = Instance.new("Frame")
    dot.Size = UDim2.fromOffset(8, 8)
    dot.Position = UDim2.new(0, 10, 0.5, -4)
    dot.BackgroundColor3 = OFF
    dot.BorderSizePixel = 0
    dot.Parent = button
    Instance.new("UICorner", dot).CornerRadius = UDim.new(1, 0)

    local bar = Instance.new("Frame")
    bar.Size = UDim2.fromOffset(3, 18)
    bar.Position = UDim2.new(0, 0, 0.5, -9)
    bar.BackgroundColor3 = ACCENT
    bar.BorderSizePixel = 0
    bar.Visible = false
    bar.Parent = button
    Instance.new("UICorner", bar).CornerRadius = UDim.new(1, 0)

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -30, 1, 0)
    label.Position = UDim2.fromOffset(26, 0)
    label.BackgroundTransparency = 1
    label.Font = Enum.Font.GothamMedium
    label.TextSize = 14
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.TextColor3 = MUTED
    label.Text = name
    label.TextScaled = true
    Instance.new("UITextSizeConstraint", label).MaxTextSize = 14
    label.Parent = button

    local page = Instance.new("ScrollingFrame")
    page.Name = name .. "Page"
    page:SetAttribute("Config", configRegistering)
    page.Size = UDim2.new(1, -(SIDE + 1), 1, -(TOP + 1))
    page.Position = UDim2.fromOffset(SIDE + 1, TOP + 1)
    page.BackgroundTransparency = 1
    page.BorderSizePixel = 0
    page.ScrollBarThickness = 3
    page.ScrollBarImageColor3 = ACCENT
    page.CanvasSize = UDim2.new()
    page.AutomaticCanvasSize = Enum.AutomaticSize.Y
    page.Visible = false
    page.Parent = main

    local pad = Instance.new("UIPadding")
    pad.PaddingTop = UDim.new(0, 10)
    pad.PaddingBottom = UDim.new(0, 10)
    pad.PaddingLeft = UDim.new(0, 10)
    pad.PaddingRight = UDim.new(0, 12)
    pad.Parent = page

    local layout = Instance.new("UIListLayout")
    layout.Padding = UDim.new(0, 8)
    layout.SortOrder = Enum.SortOrder.LayoutOrder
    layout.Parent = page

    button.MouseButton1Click:Connect(function() selectTab(name) end)
    pages[name] = page
    tabs[name] = { button = button, label = label, dot = dot, bar = bar }
    return page
end

local function makeRow(page, height)
    local row = Instance.new("Frame")
    row.Size = UDim2.new(1, 0, 0, height or 40)
    row.BackgroundColor3 = ROW
    row.BackgroundTransparency = 0.2
    row.BorderSizePixel = 0
    row.LayoutOrder = nextOrder()
    row.Parent = page
    Instance.new("UICorner", row).CornerRadius = UDim.new(0, 10)

    local rowStroke = Instance.new("UIStroke")
    rowStroke.Color = ACCENT
    rowStroke.Transparency = 0.82
    rowStroke.Thickness = 1
    rowStroke.Parent = row

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, -70, 1, 0)
    lbl.Position = UDim2.fromOffset(12, 0)
    lbl.BackgroundTransparency = 1
    lbl.Font = Enum.Font.GothamMedium
    lbl.TextSize = 14
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.TextColor3 = TEXT
    lbl.Parent = row
    return row, lbl
end

local function makeSwitch(page, text, callback, default)
    local row, lbl = makeRow(page)
    lbl.Text = text

    local btn = Instance.new("TextButton")
    btn.Size = UDim2.fromOffset(44, 22)
    btn.Position = UDim2.new(1, -56, 0.5, -11)
    btn.BackgroundColor3 = OFF
    btn.Text = ""
    btn.AutoButtonColor = false
    btn.Parent = row
    Instance.new("UICorner", btn).CornerRadius = UDim.new(1, 0)

    local knob = Instance.new("Frame")
    knob.Size = UDim2.fromOffset(18, 18)
    knob.Position = UDim2.fromOffset(2, 2)
    knob.BackgroundColor3 = Color3.new(1, 1, 1)
    knob.BorderSizePixel = 0
    knob.Parent = btn
    Instance.new("UICorner", knob).CornerRadius = UDim.new(1, 0)

    local on = default == true
    if on then
        btn.BackgroundColor3 = ACCENT
        knob.Position = UDim2.fromOffset(24, 2)
    end
    btn.MouseButton1Click:Connect(function()
        on = not on
        TweenService:Create(btn, TweenInfo.new(0.15), { BackgroundColor3 = on and ACCENT or OFF }):Play()
        TweenService:Create(knob, TweenInfo.new(0.15), {
            Position = on and UDim2.fromOffset(24, 2) or UDim2.fromOffset(2, 2),
        }):Play()
        callback(on)
    end)

    if page:GetAttribute("Config") then
        ConfigItems[text] = {
            get = function() return on end,
            set = function(v)
                on = (v == true)
                btn.BackgroundColor3 = on and ACCENT or OFF
                knob.Position = on and UDim2.fromOffset(24, 2) or UDim2.fromOffset(2, 2)
                callback(on)
            end,
        }
    end
    return row
end

-- linha com "-  valor  +"
local function makeStepper(page, labelText, labelWidth, getText, onMinus, onPlus)
    local row, lbl = makeRow(page)
    lbl.Size = UDim2.new(0, labelWidth, 1, 0)
    lbl.Text = labelText

    local function btn(text, xOffset)
        local b = Instance.new("TextButton")
        b.Size = UDim2.fromOffset(30, 24)
        b.Position = UDim2.new(1, xOffset, 0.5, -12)
        b.BackgroundColor3 = ACCENT
        b.Font = Enum.Font.GothamBold
        b.TextSize = 16
        b.TextColor3 = Color3.new(1, 1, 1)
        b.Text = text
        b.AutoButtonColor = true
        b.Parent = row
        Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
        return b
    end

    local minus = btn("-", -112)
    local plus = btn("+", -42)

    local value = Instance.new("TextLabel")
    value.Size = UDim2.fromOffset(34, 24)
    value.Position = UDim2.new(1, -80, 0.5, -12)
    value.BackgroundTransparency = 1
    value.Font = Enum.Font.GothamBold
    value.TextSize = 13
    value.TextColor3 = TEXT
    value.Text = getText()
    value.Parent = row

    minus.MouseButton1Click:Connect(function()
        onMinus()
        value.Text = getText()
    end)
    plus.MouseButton1Click:Connect(function()
        onPlus()
        value.Text = getText()
    end)
    table.insert(ConfigRefreshers, function() value.Text = getText() end)
    return row
end

----------------------------------------------------------------
-- ABA: Main
----------------------------------------------------------------
local mainPage = createTab("Main")

local aimPage = createTab("Aimbot")

-- botão que alterna entre opções {rótulo, valor}
local function makeCycle(page, labelText, options, getCurrent, onSet)
    local row, lbl = makeRow(page)
    lbl.Size = UDim2.new(0, 100, 1, 0)
    lbl.Text = labelText

    local btn = Instance.new("TextButton")
    btn.Size = UDim2.fromOffset(124, 24)
    btn.Position = UDim2.new(1, -136, 0.5, -12)
    btn.BackgroundColor3 = ACCENT
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 12
    btn.TextColor3 = Color3.new(1, 1, 1)
    btn.AutoButtonColor = true
    btn.Parent = row
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)

    local function labelOf(value)
        for _, o in ipairs(options) do
            if o[2] == value then return o[1] end
        end
        return tostring(value)
    end
    btn.Text = labelOf(getCurrent())

    btn.MouseButton1Click:Connect(function()
        local idx = 1
        for i, o in ipairs(options) do
            if o[2] == getCurrent() then
                idx = i
                break
            end
        end
        local nextOpt = options[(idx % #options) + 1]
        onSet(nextOpt[2])
        btn.Text = nextOpt[1]
    end)
    table.insert(ConfigRefreshers, function() btn.Text = labelOf(getCurrent()) end)
    return row
end

local function resolvePlayerName(text)
    text = string.lower((text or ""):gsub("^%s+", ""):gsub("%s+$", ""))
    if text == "" then return nil end
    local partial
    for _, p in ipairs(Players:GetPlayers()) do
        local n, d = string.lower(p.Name), string.lower(p.DisplayName)
        if n == text or d == text then return p.Name end
        if not partial and (n:find(text, 1, true) or d:find(text, 1, true)) then
            partial = p.Name
        end
    end
    return partial or text
end

-- lista de nomes: caixa de texto + Add + Limpar, e a lista com botão "x"
local function makePlayerList(page, titleText, list)
    local row, lbl = makeRow(page)
    lbl:Destroy()

    local box = Instance.new("TextBox")
    box.Size = UDim2.new(1, -136, 0, 26)
    box.Position = UDim2.fromOffset(8, 7)
    box.BackgroundColor3 = ACCENT_SOFT
    box.Font = Enum.Font.GothamMedium
    box.TextSize = 12
    box.TextColor3 = TEXT
    box.PlaceholderText = titleText
    box.PlaceholderColor3 = MUTED
    box.Text = ""
    box.ClearTextOnFocus = false
    box.TextXAlignment = Enum.TextXAlignment.Left
    box.Parent = row
    Instance.new("UICorner", box).CornerRadius = UDim.new(0, 6)
    local boxPad = Instance.new("UIPadding")
    boxPad.PaddingLeft = UDim.new(0, 6)
    boxPad.Parent = box

    local function smallBtn(text, xOffset, width)
        local b = Instance.new("TextButton")
        b.Size = UDim2.fromOffset(width, 24)
        b.Position = UDim2.new(1, xOffset, 0.5, -12)
        b.BackgroundColor3 = ACCENT
        b.Font = Enum.Font.GothamBold
        b.TextSize = 12
        b.TextColor3 = Color3.new(1, 1, 1)
        b.Text = text
        b.AutoButtonColor = true
        b.Parent = row
        Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
        return b
    end

    local addBtn = smallBtn("Add", -120, 44)
    local clearBtn = smallBtn("Limpar", -68, 52)

    local container = Instance.new("Frame")
    container.Size = UDim2.new(1, 0, 0, 0)
    container.AutomaticSize = Enum.AutomaticSize.Y
    container.BackgroundTransparency = 1
    container.BorderSizePixel = 0
    container.LayoutOrder = nextOrder()
    container.Parent = page

    local containerLayout = Instance.new("UIListLayout")
    containerLayout.Padding = UDim.new(0, 6)
    containerLayout.SortOrder = Enum.SortOrder.LayoutOrder
    containerLayout.Parent = container

    local function refresh()
        for _, c in ipairs(container:GetChildren()) do
            if c:IsA("GuiObject") then c:Destroy() end
        end
        for i, name in ipairs(list) do
            local r, l = makeRow(container, 30)
            l.Text = name
            l.TextSize = 13

            local x = Instance.new("TextButton")
            x.Size = UDim2.fromOffset(28, 22)
            x.Position = UDim2.new(1, -38, 0.5, -11)
            x.BackgroundColor3 = ACCENT
            x.Font = Enum.Font.GothamBold
            x.TextSize = 13
            x.TextColor3 = Color3.new(1, 1, 1)
            x.Text = "x"
            x.Parent = r
            Instance.new("UICorner", x).CornerRadius = UDim.new(0, 6)
            x.MouseButton1Click:Connect(function()
                table.remove(list, i)
                refresh()
            end)
        end
    end

    local function addName()
        local name = resolvePlayerName(box.Text)
        if not name then return end
        for _, existing in ipairs(list) do
            if string.lower(existing) == string.lower(name) then
                box.Text = ""
                return
            end
        end
        table.insert(list, name)
        box.Text = ""
        refresh()
    end

    addBtn.MouseButton1Click:Connect(addName)
    box.FocusLost:Connect(function(enter)
        if enter then addName() end
    end)
    clearBtn.MouseButton1Click:Connect(function()
        table.clear(list)
        refresh()
    end)
    refresh()
end

-- principal
makeSwitch(aimPage, "Aimbot (Silent)", function(v)
    State.Aimbot = v
    if not v then
        currentTarget = nil
        smoothedTargetPosition = nil
    end
end)

makeSwitch(aimPage, "Autoshoot", function(v)
    State.Autoshoot = v
end)

makeSwitch(aimPage, "Auto Reload", function(v)
    State.AutoReload = v
end)

makeCycle(aimPage, "Método", {
    { "Raycast", "Raycast" },
    { "FindPartOnRay", "FindPartOnRay" },
    { "RayIgnoreList", "FindPartOnRayWithIgnoreList" },
    { "RayWhitelist", "FindPartOnRayWithWhitelist" },
}, function() return State.Method end, function(v) State.Method = v end)

makeCycle(aimPage, "Parte alvo", {
    { "Head", "Head" },
    { "HumanoidRootPart", "HumanoidRootPart" },
    { "Torso", "Torso" },
    { "Random", "Random" },
}, function() return State.TargetPart end, function(v) State.TargetPart = v end)

makeCycle(aimPage, "Modo de mira", {
    { "FOV", "FOV" },
    { "Distância", "Distance" },
}, function() return State.AimMode end, function(v) State.AimMode = v end)

makeStepper(aimPage, "Hit chance", 100,
    function() return State.HitChance .. "%" end,
    function() State.HitChance = math.clamp(State.HitChance - 5, 0, 100) end,
    function() State.HitChance = math.clamp(State.HitChance + 5, 0, 100) end)

local function stepSmoothing(delta)
    State.Smoothing = math.clamp(math.floor((State.Smoothing + delta) * 10 + 0.5) / 10, 0, 1)
end
makeStepper(aimPage, "Smoothing", 100,
    function() return string.format("%.1f", State.Smoothing) end,
    function() stepSmoothing(-0.1) end,
    function() stepSmoothing(0.1) end)

makeStepper(aimPage, "Distância máx.", 110,
    function() return tostring(State.AimDist) end,
    function() State.AimDist = math.clamp(State.AimDist - State.AimDistStep, State.AimDistMin, State.AimDistMax) end,
    function() State.AimDist = math.clamp(State.AimDist + State.AimDistStep, State.AimDistMin, State.AimDistMax) end)

-- FOV
makeSwitch(aimPage, "Mostrar FOV", function(v)
    State.FOVEnabled = v
end, true)

makeStepper(aimPage, "Raio do FOV", 100,
    function() return tostring(State.FOV) end,
    function() State.FOV = math.clamp(State.FOV - State.Step, State.MinFOV, State.MaxFOV); updateFOVCircle() end,
    function() State.FOV = math.clamp(State.FOV + State.Step, State.MinFOV, State.MaxFOV); updateFOVCircle() end)

makeStepper(aimPage, "Espessura FOV", 110,
    function() return tostring(State.FOVThickness) end,
    function() State.FOVThickness = math.clamp(State.FOVThickness - 1, 1, 6); fovStroke.Thickness = State.FOVThickness end,
    function() State.FOVThickness = math.clamp(State.FOVThickness + 1, 1, 6); fovStroke.Thickness = State.FOVThickness end)

local colorRow, colorLbl = makeRow(aimPage)
colorLbl.Size = UDim2.new(0, 70, 1, 0)
colorLbl.Text = "Cor FOV"

local FOVColors = {
    { name = "Verde", color = Color3.fromRGB(0, 255, 80) },
    { name = "Azul escuro", color = Color3.fromRGB(0, 40, 160) },
    { name = "Vermelho", color = Color3.fromRGB(255, 30, 30) },
    { name = "Preto", color = Color3.fromRGB(0, 0, 0) },
}

local colorButtons = {}

local function selectColor(index)
    State.FOVColorIndex = index
    fovStroke.Color = FOVColors[index].color
    for i, b in ipairs(colorButtons) do
        local st = b:FindFirstChildOfClass("UIStroke")
        if i == index then
            st.Color = ACCENT_D
            st.Thickness = 2
        else
            st.Color = Color3.fromRGB(205, 200, 225)
            st.Thickness = 1
        end
    end
end

for i, c in ipairs(FOVColors) do
    local b = Instance.new("TextButton")
    b.Name = c.name
    b.Size = UDim2.fromOffset(28, 24)
    b.Position = UDim2.new(1, -140 + (i - 1) * 34, 0.5, -12)
    b.BackgroundColor3 = c.color
    b.Text = ""
    b.AutoButtonColor = false
    b.Parent = colorRow
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
    Instance.new("UIStroke", b)
    colorButtons[i] = b
    b.MouseButton1Click:Connect(function() selectColor(i) end)
end

selectColor(1)
ConfigHooks.selectFOVColor = selectColor

-- checagens
makeSwitch(aimPage, "Team Check", function(v) State.TeamCheck = v end, true)
makeSwitch(aimPage, "Wall Check", function(v) State.WallCheck = v end, true)
makeSwitch(aimPage, "Ignorar amigos", function(v) State.FriendCheck = v end, true)
makeSwitch(aimPage, "Ignorar ForceField", function(v) State.ForceFieldCheck = v end, true)
makeSwitch(aimPage, "Ignorar caídos", function(v) State.IgnoreDowned = v end, true)
makeSwitch(aimPage, "Prever movimento", function(v) State.Predict = v end, true)
makeSwitch(aimPage, "Hostile Check", function(v) State.HostileCheck = v end, false)
makeSwitch(aimPage, "Trespass Check", function(v) State.TrespassCheck = v end, false)

-- times alvo
makeSwitch(aimPage, "Mirar Inmates", function(v) State.TargetTeams.Inmates = v end, State.TargetTeams.Inmates)
makeSwitch(aimPage, "Mirar Guards", function(v) State.TargetTeams.Guards = v end, State.TargetTeams.Guards)
makeSwitch(aimPage, "Mirar Criminals", function(v) State.TargetTeams.Criminals = v end, State.TargetTeams.Criminals)

-- jogadores específicos
makePlayerList(aimPage, "Mirar só em (nome)", State.TargetOnPlayer)
makePlayerList(aimPage, "Ignorar jogador (nome)", State.IgnoreTargets)

-- TROCAR ARMAS (chave + lista de armas + botão diminuir/abrir)
local weaponList
local refreshWeaponList

local swapSwitchRow = makeSwitch(mainPage, "Trocar armas", function(v)
    State.SwapWeapons = v
    if not v then swapIndex = 0 end
    if v and refreshWeaponList then refreshWeaponList() end
end)

local collapseBtn = Instance.new("TextButton")
collapseBtn.Size = UDim2.fromOffset(30, 24)
collapseBtn.Position = UDim2.new(1, -96, 0.5, -12)
collapseBtn.BackgroundColor3 = ACCENT
collapseBtn.Font = Enum.Font.GothamBold
collapseBtn.TextSize = 16
collapseBtn.TextColor3 = Color3.new(1, 1, 1)
collapseBtn.Text = "-"
collapseBtn.Parent = swapSwitchRow
Instance.new("UICorner", collapseBtn).CornerRadius = UDim.new(0, 6)

local swapGroup = Instance.new("Frame")
swapGroup.Name = "SwapGroup"
swapGroup.Size = UDim2.new(1, 0, 0, 0)
swapGroup.AutomaticSize = Enum.AutomaticSize.Y
swapGroup.BackgroundTransparency = 1
swapGroup.BorderSizePixel = 0
swapGroup.LayoutOrder = nextOrder()
swapGroup.Parent = mainPage

local swapGroupLayout = Instance.new("UIListLayout")
swapGroupLayout.Padding = UDim.new(0, 8)
swapGroupLayout.SortOrder = Enum.SortOrder.LayoutOrder
swapGroupLayout.Parent = swapGroup

local pickRow, pickLbl = makeRow(swapGroup)
pickLbl.Size = UDim2.new(0, 110, 1, 0)
pickLbl.Text = "Escolher armas"

local refreshBtn = Instance.new("TextButton")
refreshBtn.Size = UDim2.fromOffset(70, 24)
refreshBtn.Position = UDim2.new(1, -80, 0.5, -12)
refreshBtn.BackgroundColor3 = ACCENT
refreshBtn.Font = Enum.Font.GothamBold
refreshBtn.TextSize = 12
refreshBtn.TextColor3 = Color3.new(1, 1, 1)
refreshBtn.Text = "Atualizar"
refreshBtn.Parent = pickRow
Instance.new("UICorner", refreshBtn).CornerRadius = UDim.new(0, 6)

weaponList = Instance.new("Frame")
weaponList.Name = "WeaponList"
weaponList.Size = UDim2.new(1, 0, 0, 0)
weaponList.AutomaticSize = Enum.AutomaticSize.Y
weaponList.BackgroundTransparency = 1
weaponList.BorderSizePixel = 0
weaponList.LayoutOrder = nextOrder()
weaponList.Parent = swapGroup

local weaponListLayout = Instance.new("UIListLayout")
weaponListLayout.Padding = UDim.new(0, 8)
weaponListLayout.SortOrder = Enum.SortOrder.LayoutOrder
weaponListLayout.Parent = weaponList

refreshWeaponList = function()
    for _, child in ipairs(weaponList:GetChildren()) do
        if child:IsA("GuiObject") then child:Destroy() end
    end

    local seen, names = {}, {}
    for _, t in ipairs(getWeapons()) do
        if not seen[t.Name] then
            seen[t.Name] = true
            table.insert(names, t.Name)
        end
    end

    for name in pairs(State.SwapSelected) do
        if not seen[name] then State.SwapSelected[name] = nil end
    end

    if #names == 0 then
        local row, lbl = makeRow(weaponList)
        lbl.Size = UDim2.new(1, -24, 1, 0)
        lbl.TextColor3 = MUTED
        lbl.Text = "Nenhuma arma encontrada"
        return
    end

    for _, name in ipairs(names) do
        makeSwitch(weaponList, name, function(on)
            State.SwapSelected[name] = on or nil
        end, State.SwapSelected[name] == true)
    end
end

refreshBtn.MouseButton1Click:Connect(refreshWeaponList)
refreshWeaponList()

collapseBtn.MouseButton1Click:Connect(function()
    swapGroup.Visible = not swapGroup.Visible
    collapseBtn.Text = swapGroup.Visible and "-" or "+"
end)

----------------------------------------------------------------
-- ABA: ESP
----------------------------------------------------------------
local espPage = createTab("ESP")

makeSwitch(espPage, "ESP", function(v)
    State.ESP = v
    if v then
        syncESP()
        applyESPOptions()
    else
        clearAllESP()
    end
end)

makeSwitch(espPage, "Linha ESP", function(v) State.ESPLine = v; applyESPOptions() end)
makeSwitch(espPage, "Caixa ESP", function(v) State.ESPBox = v; applyESPOptions() end)
makeSwitch(espPage, "Nick", function(v) State.ESPName = v; applyESPOptions() end)

----------------------------------------------------------------
-- ABA: Player
----------------------------------------------------------------
local playerPage = createTab("Player")

makeSwitch(playerPage, "Speed", function(v)
    State.Speed = v
    if v then
        local hum = getHumanoid()
        if hum and hum.WalkSpeed ~= State.SpeedValue then
            originalSpeed = hum.WalkSpeed
        end
    else
        restoreSpeed()
    end
end)

makeStepper(playerPage, "Velocidade", 90,
    function() return tostring(State.SpeedValue) end,
    function() State.SpeedValue = math.clamp(State.SpeedValue - State.SpeedStep, State.MinSpeed, State.MaxSpeed) end,
    function() State.SpeedValue = math.clamp(State.SpeedValue + State.SpeedStep, State.MinSpeed, State.MaxSpeed) end)

makeSwitch(playerPage, "Noclip", function(v)
    State.Noclip = v
    if not v then restoreNoclip() end
end)

makeSwitch(playerPage, "Pulo infinito", function(v)
    State.InfJump = v
end)

----------------------------------------------------------------
-- ABA: Conf (salvar / carregar as opções ativadas)
----------------------------------------------------------------
configRegistering = false -- a partir daqui, as abas não entram na configuração

do
    local HttpService = game:GetService("HttpService")
    local CONFIG_FILE = "KilluaHub_config.json"
    local AUTOLOAD_FILE = "KilluaHub_autoload.txt"

    local confPage = createTab("Conf")

    -- valores (steppers e botões de opção) que também são salvos
    local CONFIG_VALUES = {
        { name = "FOV", min = State.MinFOV, max = State.MaxFOV },
        { name = "HitChance", min = 0, max = 100 },
        { name = "Smoothing", min = 0, max = 1 },
        { name = "AimDist", min = State.AimDistMin, max = State.AimDistMax },
        { name = "FOVThickness", min = 1, max = 6 },
        { name = "SpeedValue", min = State.MinSpeed, max = State.MaxSpeed },
        { name = "Method", allowed = { Raycast = true, FindPartOnRay = true,
            FindPartOnRayWithIgnoreList = true, FindPartOnRayWithWhitelist = true } },
        { name = "TargetPart", allowed = { Head = true, HumanoidRootPart = true, Torso = true, Random = true } },
        { name = "AimMode", allowed = { FOV = true, Distance = true } },
    }

    local statusRow, statusLbl = makeRow(confPage, 40)
    statusLbl.Size = UDim2.new(1, -24, 1, 0)
    statusLbl.TextSize = 12
    statusLbl.TextWrapped = true
    statusLbl.TextColor3 = MUTED
    statusLbl.Text = "Salva as opções ativas do hub neste aparelho."

    local function setStatus(text, good)
        statusLbl.Text = text
        statusLbl.TextColor3 = good and Color3.fromRGB(0, 150, 60) or Color3.fromRGB(220, 50, 50)
    end

    local function collectConfig()
        local data = { version = 1, switches = {}, values = {} }
        for name, item in pairs(ConfigItems) do
            data.switches[name] = item.get()
        end
        for _, def in ipairs(CONFIG_VALUES) do
            data.values[def.name] = State[def.name]
        end
        data.values.FOVColorIndex = State.FOVColorIndex
        return data
    end

    local function applyConfig(data)
        local values = type(data.values) == "table" and data.values or {}
        local switches = type(data.switches) == "table" and data.switches or {}

        -- valores primeiro (os switches podem depender deles)
        for _, def in ipairs(CONFIG_VALUES) do
            local v = values[def.name]
            if def.allowed then
                if type(v) == "string" and def.allowed[v] then State[def.name] = v end
            elseif type(v) == "number" then
                State[def.name] = math.clamp(v, def.min, def.max)
            end
        end

        updateFOVCircle()
        fovStroke.Thickness = State.FOVThickness
        if type(values.FOVColorIndex) == "number" and ConfigHooks.selectFOVColor then
            local idx = math.floor(values.FOVColorIndex)
            if idx >= 1 and idx <= 4 then pcall(ConfigHooks.selectFOVColor, idx) end
        end
        for _, refresh in ipairs(ConfigRefreshers) do
            pcall(refresh)
        end

        for name, item in pairs(ConfigItems) do
            local v = switches[name]
            if type(v) == "boolean" then
                pcall(item.set, v)
            end
        end
    end

    local function saveConfig()
        if not writefile then
            setStatus("Seu executor não consegue salvar arquivos", false)
            return
        end
        local ok = pcall(function()
            writefile(CONFIG_FILE, HttpService:JSONEncode(collectConfig()))
        end)
        if ok then setStatus("Configurações salvas!", true) else setStatus("Falha ao salvar", false) end
    end

    local function loadConfig(silent)
        if not (readfile and isfile) then
            if not silent then setStatus("Seu executor não consegue ler arquivos", false) end
            return
        end
        local okExists, exists = pcall(isfile, CONFIG_FILE)
        if not (okExists and exists) then
            if not silent then setStatus("Nenhuma configuração salva ainda", false) end
            return
        end
        local ok, data = pcall(function()
            return HttpService:JSONDecode(readfile(CONFIG_FILE))
        end)
        if not ok or type(data) ~= "table" then
            if not silent then setStatus("Arquivo de configuração inválido", false) end
            return
        end
        applyConfig(data)
        if not silent then setStatus("Configurações carregadas!", true) end
    end

    local function deleteConfig()
        if not delfile then
            setStatus("Seu executor não consegue apagar arquivos", false)
            return
        end
        local okExists, exists = pcall(isfile or function() return false end, CONFIG_FILE)
        if not (okExists and exists) then
            setStatus("Nenhuma configuração salva", false)
            return
        end
        local ok = pcall(delfile, CONFIG_FILE)
        if ok then setStatus("Configuração apagada", true) else setStatus("Falha ao apagar", false) end
    end

    local function makeActionRow(text, onClick)
        local row, lbl = makeRow(confPage, 40)
        lbl:Destroy()
        local b = Instance.new("TextButton")
        b.Size = UDim2.new(1, -16, 0, 28)
        b.Position = UDim2.fromOffset(8, 6)
        b.BackgroundColor3 = ACCENT
        b.Font = Enum.Font.GothamBold
        b.TextSize = 13
        b.TextColor3 = Color3.new(1, 1, 1)
        b.Text = text
        b.Parent = row
        Instance.new("UICorner", b).CornerRadius = UDim.new(0, 8)
        b.MouseButton1Click:Connect(onClick)
    end

    makeActionRow("Salvar configurações", saveConfig)
    makeActionRow("Carregar configurações", function() loadConfig(false) end)

    -- carregar sozinho ao abrir o hub (a escolha fica guardada num arquivo)
    local function autoloadEnabled()
        if not (isfile and readfile) then return false end
        local ok, flag = pcall(function()
            return isfile(AUTOLOAD_FILE) and readfile(AUTOLOAD_FILE) or ""
        end)
        return ok and flag == "1"
    end

    makeSwitch(confPage, "Carregar ao iniciar", function(v)
        if writefile then
            pcall(writefile, AUTOLOAD_FILE, v and "1" or "0")
        end
        if v then
            setStatus("Vai carregar a configuração salva ao abrir o hub", true)
        else
            setStatus("Carregamento automático desligado", true)
        end
    end, autoloadEnabled())

    makeActionRow("Apagar configuração salva", deleteConfig)

    ConfigHooks.load = loadConfig
    ConfigHooks.autoloadEnabled = autoloadEnabled
end

----------------------------------------------------------------
-- ABA: Créditos
----------------------------------------------------------------
local creditsPage = createTab("Créditos")

do
    local row, lbl = makeRow(creditsPage)
    lbl.Size = UDim2.new(1, -24, 1, 0)
    lbl.Text = "feito por killua_ds22"
end

----------------------------------------------------------------
-- ABA: ADMIN (secreta: só aparece com a KEY_ADMIN)
----------------------------------------------------------------
if isAdminKey then
    local adminPage = createTab("ADMIN")

    makeSwitch(adminPage, "Fly", function(v)
        State.Fly = v
        if v then startFly() else stopFly() end
    end)

    makeStepper(adminPage, "Velocidade fly", 110,
        function() return tostring(State.FlySpeed) end,
        function() State.FlySpeed = math.clamp(State.FlySpeed - State.FlyStep, State.FlyMin, State.FlyMax) end,
        function() State.FlySpeed = math.clamp(State.FlySpeed + State.FlyStep, State.FlyMin, State.FlyMax) end)

    makeSwitch(adminPage, "Cor da bala", function(v)
        CustomBulletColorEnabled = v
    end)

    local bulletRow, bulletLbl = makeRow(adminPage)
    bulletLbl.Size = UDim2.new(0, 44, 1, 0)
    bulletLbl.Text = "Cor"

    local BulletColors = {
        { name = "Amarelo", color = Color3.fromRGB(255, 255, 0) },
        { name = "Vermelho", color = Color3.fromRGB(255, 40, 40) },
        { name = "Azul", color = Color3.fromRGB(40, 120, 255) },
        { name = "Verde", color = Color3.fromRGB(0, 255, 80) },
        { name = "Roxo", color = Color3.fromRGB(170, 70, 255) },
        { name = "Rosa", color = Color3.fromRGB(255, 100, 200) },
        { name = "Branco", color = Color3.fromRGB(255, 255, 255) },
    }
    local bulletButtons = {}

    local function selectBulletColor(index)
        CustomBulletColor = BulletColors[index].color
        for i, b in ipairs(bulletButtons) do
            local st = b:FindFirstChildOfClass("UIStroke")
            if i == index then
                st.Color = ACCENT_D
                st.Thickness = 2.5
            else
                st.Color = Color3.fromRGB(205, 200, 225)
                st.Thickness = 1
            end
        end
    end

    for i, c in ipairs(BulletColors) do
        local b = Instance.new("TextButton")
        b.Name = c.name
        b.Size = UDim2.fromOffset(24, 24)
        b.Position = UDim2.new(1, -216 + (i - 1) * 30, 0.5, -12)
        b.BackgroundColor3 = c.color
        b.Text = ""
        b.AutoButtonColor = false
        b.Parent = bulletRow
        Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
        local st = Instance.new("UIStroke")
        st.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        st.Parent = b
        bulletButtons[i] = b
        b.MouseButton1Click:Connect(function() selectBulletColor(i) end)
    end
    selectBulletColor(1)

    local tipRow, tipLbl = makeRow(adminPage, 62)
    tipLbl.Size = UDim2.new(1, -24, 1, 0)
    tipLbl.TextSize = 12
    tipLbl.TextWrapped = true
    tipLbl.TextColor3 = MUTED
    tipLbl.Text = "Joystick/WASD anda na direção da câmera. PC: Space sobe, Shift/Q desce. Celular: olhe pra cima ou pra baixo."
end

----------------------------------------------------------------
-- ABA: COISAX_DDONO (secreta: só aparece com a OWNER_KEY67)
----------------------------------------------------------------
if isOwnerKey then
    local ownerPage = createTab("COISAX_DDONO")

    local row, lbl = makeRow(ownerPage, 50)
    lbl.Size = UDim2.new(1, -24, 1, 0)
    lbl.TextSize = 12
    lbl.TextWrapped = true
    lbl.TextColor3 = MUTED
    lbl.Text = "Aba secreta liberada. Ainda sem funções: me diga o que colocar aqui."
end

selectTab("Main")

-- carrega a configuração salva (se "Carregar ao iniciar" estiver ligado)
if ConfigHooks.autoloadEnabled and ConfigHooks.load and ConfigHooks.autoloadEnabled() then
    pcall(ConfigHooks.load, true)
end

----------------------------------------------------------------
-- ABRIR / FECHAR MENU
----------------------------------------------------------------
local openBtn = Instance.new("TextButton")
openBtn.Name = "OpenButton"
openBtn.Size = UDim2.fromOffset(42, 42)
openBtn.BackgroundColor3 = ACCENT
openBtn.Font = Enum.Font.GothamBold
openBtn.TextSize = 28
openBtn.TextColor3 = Color3.new(1, 1, 1)
openBtn.Text = "+"
openBtn.AutoButtonColor = false
openBtn.Visible = false
openBtn.Parent = gui
Instance.new("UICorner", openBtn).CornerRadius = UDim.new(1, 0)

local openStroke = Instance.new("UIStroke")
openStroke.Color = Color3.new(1, 1, 1)
openStroke.Thickness = 1.2
openStroke.Parent = openBtn

local function setMenuOpen(open)
    if open then
        main.Position = openBtn.Position
        mainScale.Scale = 0.9
        main.Visible = true
        openBtn.Visible = false
        TweenService:Create(
            mainScale,
            TweenInfo.new(0.2, Enum.EasingStyle.Back, Enum.EasingDirection.Out),
            { Scale = 1 }
        ):Play()
    else
        openBtn.Position = main.Position
        main.Visible = false
        openBtn.Visible = true
    end
end

local function toggleMenu()
    setMenuOpen(not main.Visible)
end

minimizeBtn.MouseButton1Click:Connect(function()
    setMenuOpen(false)
end)

do
    local dragging, moved, dragStart, startPos = false, false, nil, nil

    openBtn.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
     
