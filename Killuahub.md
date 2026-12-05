--[[
    Killua Hub | Prison Life
    Menu em abas (lista lateral): Main, ESP, Créditos
    Aimbot: "Mira automática" ligada = mira sozinho (funciona no celular); desligada = segure o botão direito
    Botão "-" no topo fecha o menu (vira um "+" arrastável); RightShift também abre/fecha
]]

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

----------------------------------------------------------------
-- ESTADO
----------------------------------------------------------------
local State = {
    ESP = false,
    ESPLine = false,
    ESPBox = false,
    ESPName = false,
    Aimbot = false,
    AimAlways = true,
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
    Smooth = 0.6,
    AimDist = 150,
    AimDistMin = 25,
    AimDistMax = 1000,
    AimDistStep = 25,
    AimHead = true,
    Predict = true,
    Lead = 0.06,
    TeamCheck = true,
    WallCheck = true,
    IgnoreDowned = true,
    IgnoreInmates = true,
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
    gui.Parent = (gethui and gethui()) or CoreGui
end)
if not okParent or not gui.Parent then
    gui.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

----------------------------------------------------------------
-- FOV CIRCLE (centro da tela)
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

----------------------------------------------------------------
-- ESP (Linha / Caixa / Nick) — versão leve
-- * só cria/atualiza o que está ligado
-- * cria o ESP por eventos (personagem nasce/morre), sem varrer todo mundo
-- * texto e cor atualizam 2x por segundo e só quando mudam
-- * as linhas só rodam por frame quando "Linha ESP" está ligada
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

    -- ignora quem está morto
    local hum = char:FindFirstChildOfClass("Humanoid")
    if hum and hum.Health <= 0 then
        removeESP(player)
        return
    end

    removeESP(player)
    local color = player.TeamColor.Color

    -- caixa (tamanho em studs, acompanha a distância)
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

    -- nick (menor)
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

    -- linha (tracer): sai do meio da base da tela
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

    -- some na hora em que o jogador morre
    if hum then
        hum.Died:Connect(function()
            removeESP(player)
        end)
    end
end

-- cria o que faltar e remove o que sobrou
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

-- aplica as chaves (Linha/Caixa/Nick) só quando você mexe nelas
local function applyESPOptions()
    for _, obj in pairs(espObjects) do
        obj.box.Enabled = State.ESP and State.ESPBox
        obj.name.Enabled = State.ESP and State.ESPName
        if not (State.ESP and State.ESPLine) then
            obj.line.Visible = false
        end
    end
end

-- eventos: cria quando o personagem nasce, remove quando some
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

-- texto e cor: 2x por segundo, só escreve se mudou (+ checagem de segurança a cada 2s)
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

-- linhas: só roda por frame com ESP + Linha ligados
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
-- AIMBOT
----------------------------------------------------------------
local wallParams = RaycastParams.new()
wallParams.FilterType = Enum.RaycastFilterType.Exclude

-- true se dá pra ver a cabeça do alvo (nada sólido no caminho)
local function isVisible(head, char)
    local origin = Camera.CFrame.Position
    local ignore = { LocalPlayer.Character }
    for _ = 1, 6 do
        wallParams.FilterDescendantsInstances = ignore
        local hit = workspace:Raycast(origin, head.Position - origin, wallParams)
        if not hit then return true end
        local inst = hit.Instance
        if inst:IsDescendantOf(char) then return true end
        -- peças invisíveis ou sem colisão não bloqueiam
        if inst.Transparency >= 0.9 or not inst.CanCollide then
            table.insert(ignore, inst)
        else
            return false
        end
    end
    return false
end

local lockedPlayer -- alvo travado: continua nele enquanto ele estiver válido

local function getAimPart(char)
    if State.AimHead then
        return char:FindFirstChild("Head") or char:FindFirstChild("HumanoidRootPart")
    end
    return char:FindFirstChild("UpperTorso")
        or char:FindFirstChild("Torso")
        or char:FindFirstChild("HumanoidRootPart")
end

-- devolve (parte, distância do centro, personagem) se o jogador é um alvo válido
local function candidate(player, radius, center)
    if player == LocalPlayer then return nil end
    if State.TeamCheck and player.Team ~= nil and player.Team == LocalPlayer.Team then return nil end
    -- ignora os Inmates (presos)
    if State.IgnoreInmates and player.Team ~= nil and string.lower(player.Team.Name) == "inmates" then
        return nil
    end
    local char = player.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health <= 0 then return nil end

    -- ignora quem está caído (derrubado, ragdoll ou sem controle)
    if State.IgnoreDowned then
        local st = hum:GetState()
        if hum.PlatformStand
            or st == Enum.HumanoidStateType.FallingDown
            or st == Enum.HumanoidStateType.Ragdoll
            or st == Enum.HumanoidStateType.Physics then
            return nil
        end
    end

    local part = getAimPart(char)
    if not part then return nil end

    -- ignora quem está longe demais
    if (part.Position - Camera.CFrame.Position).Magnitude > State.AimDist then return nil end

    local pos, onScreen = Camera:WorldToViewportPoint(part.Position)
    if not onScreen then return nil end
    local d = (Vector2.new(pos.X, pos.Y) - center).Magnitude
    if d > radius then return nil end
    return part, d, char
end

local function getTarget()
    local viewport = Camera.ViewportSize
    local center = Vector2.new(viewport.X / 2, viewport.Y / 2)

    -- 1) mantém o alvo travado enquanto ele ainda for válido (margem maior que o FOV)
    if lockedPlayer and lockedPlayer.Parent then
        local part, _, char = candidate(lockedPlayer, State.FOV * 1.4, center)
        if part and (not State.WallCheck or isVisible(part, char)) then
            return part
        end
    end
    lockedPlayer = nil

    -- 2) escolhe o mais perto do centro; só checa parede começando pelo mais perto
    local list = {}
    for _, player in ipairs(Players:GetPlayers()) do
        local part, d, char = candidate(player, State.FOV, center)
        if part then
            table.insert(list, { player = player, part = part, d = d, char = char })
        end
    end
    table.sort(list, function(x, y) return x.d < y.d end)

    for _, c in ipairs(list) do
        if not State.WallCheck or isVisible(c.part, c.char) then
            lockedPlayer = c.player
            return c.part
        end
    end
    return nil
end

local function aimStep()
    Camera = workspace.CurrentCamera
    fovCircle.Visible = State.Aimbot
    if not State.Aimbot or not Camera then
        lockedPlayer = nil
        return
    end

    local holding = State.AimAlways
        or UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2)
    if not holding then
        lockedPlayer = nil
        return
    end

    local target = getTarget()
    if not target then return end

    -- prevê pra onde o alvo vai (compensa ele correndo)
    local aimPos = target.Position
    if State.Predict then
        local root = target.Parent and target.Parent:FindFirstChild("HumanoidRootPart")
        if root then
            aimPos += root.AssemblyLinearVelocity * State.Lead
        end
    end

    local camPos = Camera.CFrame.Position
    Camera.CFrame = Camera.CFrame:Lerp(CFrame.lookAt(camPos, aimPos), State.Smooth)
end

-- roda DEPOIS do script de câmera do Roblox, senão ele sobrescreve a mira
pcall(function() RunService:UnbindFromRenderStep("KilluaAimbot") end)
RunService:BindToRenderStep("KilluaAimbot", Enum.RenderPriority.Camera.Value + 1, aimStep)

----------------------------------------------------------------
-- NOCLIP (só paredes: o chão continua sólido)
----------------------------------------------------------------
local charOriginal = {}
local worldOriginal = {}

local noclipParams = OverlapParams.new()
noclipParams.FilterType = Enum.RaycastFilterType.Exclude

local floorParams = RaycastParams.new()
floorParams.FilterType = Enum.RaycastFilterType.Exclude

-- faixa vertical (embaixo, em cima) que a peça ocupa no mundo
local function partRange(p)
    local cf, size = p.CFrame, p.Size
    local r = (math.abs(cf.RightVector.Y) * size.X
        + math.abs(cf.UpVector.Y) * size.Y
        + math.abs(cf.LookVector.Y) * size.Z) / 2
    return cf.Position.Y - r, cf.Position.Y + r
end

-- acha a peça sólida embaixo de um ponto (ignora peças já sem colisão)
local function floorUnder(origin, char)
    local ignore = { char }
    for _ = 1, 5 do
        floorParams.FilterDescendantsInstances = ignore
        local hit = workspace:Raycast(origin, Vector3.new(0, -14, 0), floorParams)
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

    -- 1) corpo sem colisão (atravessa paredes)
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

    -- 2) protege o chão: tudo que está embaixo de você e logo à frente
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

    -- 3) paredes ao redor: só peças que cruzam a altura do corpo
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
                -- chão (topo abaixo dos pés) e teto (base acima da cabeça) ficam sólidos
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
-- TROCAR ARMAS (fica alternando entre todas as armas que você tem)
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
-- SPEED (velocidade de andar ajustável)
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

-- reaplica todo frame, porque o jogo pode resetar o WalkSpeed
track(RunService.Heartbeat:Connect(function()
    if not State.Speed then return end
    local hum = getHumanoid()
    if hum and hum.Health > 0 and hum.WalkSpeed ~= State.SpeedValue then
        hum.WalkSpeed = State.SpeedValue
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

-- barra do topo (arrasta o menu)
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

-- tampa os cantos de baixo do cabeçalho (só os de cima ficam redondos)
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

-- cadeado: trava o menu no lugar (não deixa arrastar)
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

-- barra lateral com as abas, uma embaixo da outra
local sidebar = Instance.new("Frame")
sidebar.Name = "Sidebar"
sidebar.Size = UDim2.new(0, SIDE, 1, -(TOP + 1))
sidebar.Position = UDim2.fromOffset(0, TOP + 1)
sidebar.BackgroundTransparency = 1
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
    button.LayoutOrder = nextOrder()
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
    label.Parent = button

    local page = Instance.new("ScrollingFrame")
    page.Name = name .. "Page"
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
    return row
end

----------------------------------------------------------------
-- ABA: Main
----------------------------------------------------------------
local mainPage = createTab("Main")

makeSwitch(mainPage, "Aimbot", function(v)
    State.Aimbot = v
    fovCircle.Visible = v
end)

-- força da mira (1 = suave ... 10 = trava na hora)
local forceRow, forceLbl = makeRow(mainPage)
forceLbl.Size = UDim2.new(0, 100, 1, 0)
forceLbl.Text = "Força da mira"

local function forceButton(text, xOffset)
    local b = Instance.new("TextButton")
    b.Size = UDim2.fromOffset(30, 24)
    b.Position = UDim2.new(1, xOffset, 0.5, -12)
    b.BackgroundColor3 = ACCENT
    b.Font = Enum.Font.GothamBold
    b.TextSize = 16
    b.TextColor3 = Color3.new(1, 1, 1)
    b.Text = text
    b.AutoButtonColor = true
    b.Parent = forceRow
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
    return b
end

local forceMinus = forceButton("-", -112)
local forcePlus = forceButton("+", -42)

local forceValue = Instance.new("TextLabel")
forceValue.Size = UDim2.fromOffset(34, 24)
forceValue.Position = UDim2.new(1, -80, 0.5, -12)
forceValue.BackgroundTransparency = 1
forceValue.Font = Enum.Font.GothamBold
forceValue.TextSize = 13
forceValue.TextColor3 = TEXT
forceValue.Text = tostring(math.floor(State.Smooth * 10 + 0.5))
forceValue.Parent = forceRow

local function setForce(level)
    level = math.clamp(level, 1, 10)
    State.Smooth = level / 10
    forceValue.Text = tostring(level)
end

forceMinus.MouseButton1Click:Connect(function()
    setForce(math.floor(State.Smooth * 10 + 0.5) - 1)
end)
forcePlus.MouseButton1Click:Connect(function()
    setForce(math.floor(State.Smooth * 10 + 0.5) + 1)
end)

-- distância máxima do aimbot (em studs)
local distRow, distLbl = makeRow(mainPage)
distLbl.Size = UDim2.new(0, 100, 1, 0)
distLbl.Text = "Distância máx."

local function distButton(text, xOffset)
    local b = Instance.new("TextButton")
    b.Size = UDim2.fromOffset(30, 24)
    b.Position = UDim2.new(1, xOffset, 0.5, -12)
    b.BackgroundColor3 = ACCENT
    b.Font = Enum.Font.GothamBold
    b.TextSize = 16
    b.TextColor3 = Color3.new(1, 1, 1)
    b.Text = text
    b.AutoButtonColor = true
    b.Parent = distRow
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
    return b
end

local distMinus = distButton("-", -112)
local distPlus = distButton("+", -42)

local distValue = Instance.new("TextLabel")
distValue.Size = UDim2.fromOffset(34, 24)
distValue.Position = UDim2.new(1, -80, 0.5, -12)
distValue.BackgroundTransparency = 1
distValue.Font = Enum.Font.GothamBold
distValue.TextSize = 13
distValue.TextColor3 = TEXT
distValue.Text = tostring(State.AimDist)
distValue.Parent = distRow

local function setAimDist(v)
    State.AimDist = math.clamp(v, State.AimDistMin, State.AimDistMax)
    distValue.Text = tostring(State.AimDist)
end

distMinus.MouseButton1Click:Connect(function() setAimDist(State.AimDist - State.AimDistStep) end)
distPlus.MouseButton1Click:Connect(function() setAimDist(State.AimDist + State.AimDistStep) end)

-- linha do FOV
local fovRow, fovLbl = makeRow(mainPage)
fovLbl.Size = UDim2.new(0, 60, 1, 0)
fovLbl.Text = "FOV"

local function smallButton(text, xOffset)
    local b = Instance.new("TextButton")
    b.Size = UDim2.fromOffset(30, 24)
    b.Position = UDim2.new(1, xOffset, 0.5, -12)
    b.BackgroundColor3 = ACCENT
    b.Font = Enum.Font.GothamBold
    b.TextSize = 16
    b.TextColor3 = Color3.new(1, 1, 1)
    b.Text = text
    b.AutoButtonColor = true
    b.Parent = fovRow
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
    return b
end

local minus = smallButton("-", -112)
local plus = smallButton("+", -42)

local fovValue = Instance.new("TextLabel")
fovValue.Size = UDim2.fromOffset(34, 24)
fovValue.Position = UDim2.new(1, -80, 0.5, -12)
fovValue.BackgroundTransparency = 1
fovValue.Font = Enum.Font.GothamBold
fovValue.TextSize = 13
fovValue.TextColor3 = TEXT
fovValue.Text = tostring(State.FOV)
fovValue.Parent = fovRow

local function setFOV(v)
    State.FOV = math.clamp(v, State.MinFOV, State.MaxFOV)
    fovValue.Text = tostring(State.FOV)
    updateFOVCircle()
end

minus.MouseButton1Click:Connect(function() setFOV(State.FOV - State.Step) end)
plus.MouseButton1Click:Connect(function() setFOV(State.FOV + State.Step) end)

-- linha de cor do FOV
local colorRow, colorLbl = makeRow(mainPage)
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



-- TROCAR ARMAS (tudo junto: chave + lista de armas + botão diminuir/abrir)
-- nenhuma arma marcada = troca entre todas
local weaponList
local refreshWeaponList

local swapSwitchRow = makeSwitch(mainPage, "Trocar armas", function(v)
    State.SwapWeapons = v
    if not v then swapIndex = 0 end
    if v and refreshWeaponList then refreshWeaponList() end
end)

-- botão "-" (diminuir) / "+" (abrir) na própria linha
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

-- grupo que encolhe/abre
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

    -- remove da seleção armas que você não tem mais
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

-- linha da velocidade (- valor +)
local speedRow, speedLbl = makeRow(playerPage)
speedLbl.Size = UDim2.new(0, 90, 1, 0)
speedLbl.Text = "Velocidade"

local function speedButton(text, xOffset)
    local b = Instance.new("TextButton")
    b.Size = UDim2.fromOffset(30, 24)
    b.Position = UDim2.new(1, xOffset, 0.5, -12)
    b.BackgroundColor3 = ACCENT
    b.Font = Enum.Font.GothamBold
    b.TextSize = 16
    b.TextColor3 = Color3.new(1, 1, 1)
    b.Text = text
    b.AutoButtonColor = true
    b.Parent = speedRow
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
    return b
end

local speedMinus = speedButton("-", -112)
local speedPlus = speedButton("+", -42)

local speedValue = Instance.new("TextLabel")
speedValue.Size = UDim2.fromOffset(34, 24)
speedValue.Position = UDim2.new(1, -80, 0.5, -12)
speedValue.BackgroundTransparency = 1
speedValue.Font = Enum.Font.GothamBold
speedValue.TextSize = 13
speedValue.TextColor3 = TEXT
speedValue.Text = tostring(State.SpeedValue)
speedValue.Parent = speedRow

local function setSpeed(v)
    State.SpeedValue = math.clamp(v, State.MinSpeed, State.MaxSpeed)
    speedValue.Text = tostring(State.SpeedValue)
end

speedMinus.MouseButton1Click:Connect(function() setSpeed(State.SpeedValue - State.SpeedStep) end)
speedPlus.MouseButton1Click:Connect(function() setSpeed(State.SpeedValue + State.SpeedStep) end)

makeSwitch(playerPage, "Noclip", function(v)
    State.Noclip = v
    if not v then restoreNoclip() end
end)

makeSwitch(playerPage, "Pulo infinito", function(v)
    State.InfJump = v
end)

----------------------------------------------------------------
-- ABA: Log
----------------------------------------------------------------
local logPage = createTab("Log")

makeSwitch(logPage, "Mira automática", function(v)
    State.AimAlways = v
end, true)

makeSwitch(logPage, "Team Check", function(v)
    State.TeamCheck = v
end, true)

makeSwitch(logPage, "Não mirar na parede", function(v)
    State.WallCheck = v
end, true)

makeSwitch(logPage, "Ignorar caídos", function(v)
    State.IgnoreDowned = v
end, true)

makeSwitch(logPage, "Mirar na cabeça", function(v)
    State.AimHead = v
end, true)

makeSwitch(logPage, "Prever movimento", function(v)
    State.Predict = v
end, true)

makeSwitch(logPage, "Ignorar Inmates", function(v)
    State.IgnoreInmates = v
end, true)

----------------------------------------------------------------
-- ABA: Créditos
----------------------------------------------------------------
local creditsPage = createTab("Créditos")

do
    local row, lbl = makeRow(creditsPage)
    lbl.Size = UDim2.new(1, -24, 1, 0)
    lbl.Text = "feito por killua_ds22"
end

selectTab("Main")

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

-- botão "+" arrastável (clique curto abre o menu)
do
    local dragging, moved, dragStart, startPos = false, false, nil, nil

    openBtn.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            moved = false
            dragStart = input.Position
            startPos = openBtn.Position
        end
    end)

    track(UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            if delta.Magnitude > 6 then moved = true end
            if moved then
                openBtn.Position = UDim2.new(
                    startPos.X.Scale, startPos.X.Offset + delta.X,
                    startPos.Y.Scale, startPos.Y.Offset + delta.Y
                )
            end
        end
    end))

    track(UserInputService.InputEnded:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch) then
            dragging = false
            if not moved then
                setMenuOpen(true)
            end
        end
    end))
end

----------------------------------------------------------------
-- ARRASTAR MENU (pela barra do topo)
----------------------------------------------------------------
do
    local dragging, dragStart, startPos = false, nil, nil

    track(topBar.InputBegan:Connect(function(input)
        if menuLocked then return end
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = main.Position
        end
    end))

    track(UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            main.Position = UDim2.new(
                startPos.X.Scale, startPos.X.Offset + delta.X,
                startPos.Y.Scale, startPos.Y.Offset + delta.Y
            )
        end
    end))

    track(UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end))
end

-- abrir/fechar com RightShift
track(UserInputService.InputBegan:Connect(function(input, processed)
    if processed then return end
    if input.KeyCode == Enum.KeyCode.RightShift then
        toggleMenu()
    end
end))

----------------------------------------------------------------
-- CLEANUP
----------------------------------------------------------------
env.KilluaHubCleanup = function()
    State.ESP = false
    State.Aimbot = false
    State.InfJump = false
    State.Noclip = false
    State.SwapWeapons = false
    State.Speed = false
    pcall(restoreSpeed)
    pcall(restoreNoclip)
    pcall(function() RunService:UnbindFromRenderStep("KilluaAimbot") end)
    for _, c in ipairs(connections) do
        pcall(function() c:Disconnect() end)
    end
    connections = {}
    clearAllESP()
    pcall(function() gui:Destroy() end)
end
