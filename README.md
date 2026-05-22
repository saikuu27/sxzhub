-- [[ CONFIGURAÇÃO DE IDENTIDADE ]]
local NomeMenu = "SXZ HUB NEW"
local Comunidade = "Comunidade Scripter"

local ParentGui = game:GetService("CoreGui") or game:GetService("Players").LocalPlayer:WaitForChild("PlayerGui")

if ParentGui:FindFirstChild("SXZ_HubNew_UI") then
    ParentGui["SXZ_HubNew_UI"]:Destroy()
end

-- [[ ESTADOS GLOBAIS ]]
_G.AimlockAtivo = false
_G.FOVAtivo = false
_G.FOVRadius = 100 
local AlvoAtual = nil

local Flags = {
    Speed = false,
    Fly = false,
    ESP = false
}

-- [[ PALETA DE CORES ]]
local CorDourada = Color3.fromRGB(218, 165, 32)
local CorFundo = Color3.fromRGB(11, 11, 13)
local CorBotaoPadrao = Color3.fromRGB(20, 20, 24)

-- [[ INTERFACE PRINCIPAL ]]
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "SXZ_HubNew_UI"
ScreenGui.Parent = ParentGui
ScreenGui.ResetOnSpawn = false

-- [[ CÍRCULO DO FOV ]]
local FOVOuter = Instance.new("Frame")
FOVOuter.Name = "SXZ_FOV_Outer"
FOVOuter.Parent = ScreenGui
FOVOuter.BackgroundTransparency = 1
FOVOuter.AnchorPoint = Vector2.new(0.5, 0.5)
FOVOuter.Visible = false

local FOVStroke = Instance.new("UIStroke")
FOVStroke.Parent = FOVOuter
FOVStroke.Thickness = 1.5
FOVStroke.Color = CorDourada
FOVStroke.Transparency = 0.3

local FOVCorner = Instance.new("UICorner")
FOVCorner.CornerRadius = UDim.new(1, 0)
FOVCorner.Parent = FOVOuter

game:GetService("RunService").RenderStepped:Connect(function()
    if _G.FOVAtivo then
        local diametro = _G.FOVRadius * 2
        FOVOuter.Size = UDim2.new(0, diametro, 0, diametro)
        FOVOuter.Position = UDim2.new(0.5, 0, 0.5, 0)
        FOVOuter.Visible = true
    else
        FOVOuter.Visible = false
    end
end)

-- [[ CONTÊINER DO MENU PRINCIPAL ]]
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = CorFundo
MainFrame.Position = UDim2.new(0.35, 0, 0.3, 0)
MainFrame.Size = UDim2.new(0, 360, 0, 360)
MainFrame.Active = true
MainFrame.Draggable = true

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 12)
MainCorner.Parent = MainFrame

local UIStroke = Instance.new("UIStroke")
UIStroke.Parent = MainFrame
UIStroke.Thickness = 2
UIStroke.Color = CorDourada
UIStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

local Title = Instance.new("TextLabel")
Title.Parent = MainFrame
Title.BackgroundTransparency = 1
Title.Position = UDim2.new(0, 0, 0, 12)
Title.Size = UDim2.new(1, 0, 0, 20)
Title.Font = Enum.Font.GothamBold
Title.Text = NomeMenu
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.TextSize = 18

local Subtitle = Instance.new("TextLabel")
Subtitle.Parent = MainFrame
Subtitle.BackgroundTransparency = 1
Subtitle.Position = UDim2.new(0, 0, 0, 32)
Subtitle.Size = UDim2.new(1, 0, 0, 12)
Subtitle.Font = Enum.Font.Gotham
Subtitle.Text = Comunidade
Subtitle.TextColor3 = CorDourada
Subtitle.TextSize = 10

-- Container Principal de Rolagem (Menu Esquerdo/Superior)
local ScrollingFrame = Instance.new("ScrollingFrame")
ScrollingFrame.Parent = MainFrame
ScrollingFrame.BackgroundTransparency = 1
ScrollingFrame.Position = UDim2.new(0.04, 0, 0, 55)
ScrollingFrame.Size = UDim2.new(0.92, 0, 0, 290)
ScrollingFrame.CanvasSize = UDim2.new(0, 0, 0, 520)
ScrollingFrame.ScrollBarThickness = 0

local UIGridLayout = Instance.new("UIGridLayout")
UIGridLayout.Parent = ScrollingFrame
UIGridLayout.SortOrder = Enum.SortOrder.LayoutOrder
UIGridLayout.CellPadding = UDim2.new(0, 8, 0, 8)
UIGridLayout.CellSize = UDim2.new(0, 161, 0, 32)

-- Sub-container para a lista de ITENS
local ItemListFrame = Instance.new("ScrollingFrame")
ItemListFrame.Parent = MainFrame
ItemListFrame.BackgroundColor3 = Color3.fromRGB(16, 16, 19)
ItemListFrame.Position = UDim2.new(0.04, 0, 0, 215)
ItemListFrame.Size = UDim2.new(0.92, 0, 0, 95)
ItemListFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
ItemListFrame.ScrollBarThickness = 4
ItemListFrame.Visible = false

local ItemListLayout = Instance.new("UIListLayout")
ItemListLayout.Parent = ItemListFrame
ItemListLayout.SortOrder = Enum.SortOrder.Name
ItemListLayout.Padding = UDim.new(0, 4)

local ItemListCorner = Instance.new("UICorner")
ItemListCorner.CornerRadius = UDim.new(0, 6)
ItemListCorner.Parent = ItemListFrame

-- Sub-container para a lista de JOGADORES (Abas de Teleporte)
local PlayerListFrame = Instance.new("ScrollingFrame")
PlayerListFrame.Parent = MainFrame
PlayerListFrame.BackgroundColor3 = Color3.fromRGB(16, 16, 19)
PlayerListFrame.Position = UDim2.new(0.04, 0, 0, 215)
PlayerListFrame.Size = UDim2.new(0.92, 0, 0, 95)
PlayerListFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
PlayerListFrame.ScrollBarThickness = 4
PlayerListFrame.Visible = false

local PlayerListLayout = Instance.new("UIListLayout")
PlayerListLayout.Parent = PlayerListFrame
PlayerListLayout.SortOrder = Enum.SortOrder.Name
PlayerListLayout.Padding = UDim.new(0, 4)

local PlayerListCorner = Instance.new("UICorner")
PlayerListCorner.CornerRadius = UDim.new(0, 6)
PlayerListCorner.Parent = PlayerListFrame

local function CriarBotao(texto, callback)
    local Botao = Instance.new("TextButton")
    Botao.BackgroundColor3 = CorBotaoPadrao
    Botao.Font = Enum.Font.GothamSemibold
    Botao.Text = texto
    Botao.TextColor3 = Color3.fromRGB(240, 240, 240)
    Botao.TextSize = 11
    Botao.Parent = ScrollingFrame
    
    local Corner = Instance.new("UICorner")
    Corner.CornerRadius = UDim.new(0, 6)
    Corner.Parent = Botao

    Botao.MouseButton1Click:Connect(function() callback(Botao) end)
    return Botao
end

local OpenButton = Instance.new("TextButton")
OpenButton.Name = "OpenButton"
OpenButton.Parent = ScreenGui
OpenButton.BackgroundColor3 = CorFundo
OpenButton.Position = UDim2.new(0.02, 0, 0.4, 0)
OpenButton.Size = UDim2.new(0, 65, 0, 30)
OpenButton.Font = Enum.Font.GothamBold
OpenButton.Text = "ABRIR"
OpenButton.TextColor3 = Color3.fromRGB(255, 255, 255)
OpenButton.TextSize = 10
OpenButton.Visible = false
OpenButton.Active = true
OpenButton.Draggable = true

local OpenCorner = Instance.new("UICorner")
OpenCorner.CornerRadius = UDim.new(0, 6)
OpenCorner.Parent = OpenButton

local OpenStroke = Instance.new("UIStroke")
OpenStroke.Parent = OpenButton
OpenStroke.Thickness = 1.5
OpenStroke.Color = CorDourada

OpenButton.MouseButton1Click:Connect(function()
    MainFrame.Visible = true
    OpenButton.Visible = false
end)

-- [[ ENGINES DO JOGO ]]
local Camera = game:GetService("Workspace").CurrentCamera
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local RunService = game:GetService("RunService")

local function alvoEhValido(p)
    return p and p.Character and p.Character:FindFirstChild("Head") and p.Character:FindFirstChild("Humanoid") and p.Character.Humanoid.Health > 0
end

local function obterAlvoAtivo()
    local alvo, menorDistanciaTela = nil, math.huge
    local centroTela = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    local raioMaximoAdmitido = _G.FOVAtivo and _G.FOVRadius or 140

    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and alvoEhValido(p) then
            local screenPos, visivel = Camera:WorldToViewportPoint(p.Character.Head.Position)
            if visivel then
                local distCentro = (Vector2.new(screenPos.X, screenPos.Y) - centroTela).Magnitude
                if distCentro <= raioMaximoAdmitido and distCentro < menorDistanciaTela then
                    alvo = p
                    menorDistanciaTela = distCentro
                end
            end
        end
    end
    return alvo
end

-- [[ 1. MOTOR DO AIMLOCK DINÂMICO ]]
CriarBotao("Aimlock: DESLIGADO", function(self)
    _G.AimlockAtivo = not _G.AimlockAtivo
    if _G.AimlockAtivo then
        self.Text = "Aimlock: ATIVADO"
        self.BackgroundColor3 = Color3.fromRGB(150, 110, 15)
        
        task.spawn(function()
            while _G.AimlockAtivo do
                local alvoAlinhado = obterAlvoAtivo()
                if alvoAlinhado then
                    AlvoAtual = alvoAlinhado
                    pcall(function()
                        local posicaoAlvo = AlvoAtual.Character.Head.Position
                        Camera.CFrame = CFrame.lookAt(Camera.CFrame.Position, posicaoAlvo)
                    end)
                else
                    AlvoAtual = nil
                end
                RunService.RenderStepped:Wait()
            end
            AlvoAtual = nil
        end)
    else
        self.Text = "Aimlock: DESLIGADO"
        self.BackgroundColor3 = CorBotaoPadrao
        AlvoAtual = nil
    end
end)

-- [[ 2. CONTROLES DO FOV ]]
CriarBotao("Círculo FOV: DESLIGADO", function(self)
    _G.FOVAtivo = not _G.FOVAtivo
    if _G.FOVAtivo then
        self.Text = "Círculo FOV: ATIVADO"
        self.BackgroundColor3 = Color3.fromRGB(150, 110, 15)
    else
        self.Text = "Círculo FOV: DESLIGADO"
        self.BackgroundColor3 = CorBotaoPadrao
    end
end)

CriarBotao("Aumentar FOV (+)", function()
    _G.FOVRadius = math.clamp(_G.FOVRadius + 15, 30, 500)
end)

CriarBotao("Diminuir FOV (-)", function()
    _G.FOVRadius = math.clamp(_G.FOVRadius - 15, 30, 500)
end)

-- [[ 3. ESP DE JOGADORES ]]
CriarBotao("ESP Players: OFF", function(self)
    Flags.ESP = not Flags.ESP
    self.Text = Flags.ESP and "ESP Players: ON" or "ESP Players: OFF"
    self.BackgroundColor3 = Flags.ESP and Color3.fromRGB(150, 110, 15) or CorBotaoPadrao
    
    if Flags.ESP then
        task.spawn(function()
            while Flags.ESP do
                for _, p in pairs(Players:GetPlayers()) do
                    if p ~= LocalPlayer and alvoEhValido(p) and p.Character:FindFirstChild("HumanoidRootPart") then
                        local char = p.Character
                        local root = char.HumanoidRootPart
                        
                        local hl = char:FindFirstChild("SXZ_High")
                        if not hl then
                            hl = Instance.new("Highlight")
                            hl.Name = "SXZ_High"
                            hl.FillTransparency = 1 
                            hl.OutlineColor = CorDourada
                            hl.OutlineTransparency = 0
                            hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                            hl.Parent = char
                        end
                        
                        local bbg = root:FindFirstChild("SXZ_Text")
                        if not bbg then
                            bbg = Instance.new("BillboardGui")
                            bbg.Name = "SXZ_Text"
                            bbg.AlwaysOnTop = true
                            bbg.Size = UDim2.new(0, 140, 0, 30)
                            bbg.StudsOffset = Vector3.new(0, 3, 0)
                            bbg.Parent = root
                            
                            local label = Instance.new("TextLabel")
                            label.BackgroundTransparency = 1
                            label.Size = UDim2.new(1, 0, 1, 0)
                            label.Font = Enum.Font.GothamBold
                            label.TextSize = 9
                            label.TextColor3 = Color3.fromRGB(255, 255, 255)
                            label.Parent = bbg
                        end
                        
                        local minhaPos = (LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")) and LocalPlayer.Character.HumanoidRootPart.Position or Vector3.new(0,0,0)
                        local dist = math.floor((root.Position - minhaPos).Magnitude)
                        bbg:FindFirstChildOfClass("TextLabel").Text = string.format("%s [%dm]", p.Name, dist)
                    end
                end
                task.wait(0.2)
            end
            
            for _, p in pairs(Players:GetPlayers()) do
                if p.Character then
                    if p.Character:FindFirstChild("SXZ_High") then p.Character.SXZ_High:Destroy() end
                    if p.Character:FindFirstChild("HumanoidRootPart") and p.Character.HumanoidRootPart:FindFirstChild("SXZ_Text") then
                        p.Character.HumanoidRootPart.SXZ_Text:Destroy()
                    end
                end
            end
        end)
    end
end)

-- [[ 4. MOVIMENTAÇÃO ]]
CriarBotao("Velocidade (100): OFF", function(self)
    Flags.Speed = not Flags.Speed
    self.Text = Flags.Speed and "Velocidade (100): ON" or "Velocidade (100): OFF"
    self.BackgroundColor3 = Flags.Speed and Color3.fromRGB(150, 110, 15) or CorBotaoPadrao
    task.spawn(function()
        while Flags.Speed do
            pcall(function() game:GetService("Players").LocalPlayer.Character.Humanoid.WalkSpeed = 100 end)
            task.wait(0.1)
        end
        pcall(function() game:GetService("Players").LocalPlayer.Character.Humanoid.WalkSpeed = 16 end)
    end)
end)

CriarBotao("Fly CFrame: OFF", function(self)
    Flags.Fly = not Flags.Fly
    self.Text = Flags.Fly and "Fly CFrame: ON" or "Fly CFrame: OFF"
    self.BackgroundColor3 = Flags.Fly and Color3.fromRGB(150, 110, 15) or CorBotaoPadrao
    
    task.spawn(function()
        while Flags.Fly do
            local char = LocalPlayer.Character
            local root = char and char:FindFirstChild("HumanoidRootPart")
            local hum = char and char:FindFirstChild("Humanoid")
            
            if root and hum then
                pcall(function()
                    root.Velocity = Vector3.new(0, 0.1, 0)
                    local direcao = hum.MoveDirection
                    if direcao.Magnitude > 0 then
                        root.CFrame = root.CFrame + (Camera.CFrame.LookVector * 2.3)
                    end
                end)
            end
            RunService.Heartbeat:Wait()
        end
    end)
end)

-- [[ 5. DETECÇÃO E TELEPORTE DE ITENS ]]
local ItensEscaneados = {}

local function limparListaItens()
    for _, child in pairs(ItemListFrame:GetChildren()) do
        if child:IsA("TextButton") then child:Destroy() end
    end
    ItemListFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
    ItensEscaneados = {}
end

CriarBotao("ESP Todos Itens", function()
    for _, obj in pairs(game:GetService("Workspace"):GetDescendants()) do
        if obj:IsA("Tool") or obj.Name:lower():find("coin") or obj.Name:lower():find("chest") or obj.Name:lower():find("item") or obj:FindFirstChild("ClickDetector") or obj:IsA("ProximityPrompt") then
            local alvoPart = obj:IsA("BasePart") and obj or obj:FindFirstChildOfClass("BasePart")
            if alvoPart and not alvoPart:FindFirstChild("SXZ_ItemESP") then
                local Box = Instance.new("BoxHandleAdornment")
                Box.Name = "SXZ_ItemESP"
                Box.Size = alvoPart.Size + Vector3.new(0.3, 0.3, 0.3)
                Box.Color3 = Color3.fromRGB(0, 255, 127)
                Box.AlwaysOnTop = true
                Box.ZIndex = 5
                Box.Adornee = alvoPart
                Box.Parent = alvoPart
            end
        end
    end
end)

CriarBotao("Escolher Item...", function(self)
    PlayerListFrame.Visible = false
    ItemListFrame.Visible = not ItemListFrame.Visible
    if not ItemListFrame.Visible then 
        self.Text = "Escolher Item..."
        return 
    end
    
    self.Text = "Escaneando..."
    limparListaItens()
    local alturaCanvas = 0
    
    for _, obj in pairs(game:GetService("Workspace"):GetDescendants()) do
        if obj:IsA("Tool") or obj:IsA("TouchTransmitter") or obj:FindFirstChild("ClickDetector") or obj:IsA("ProximityPrompt") or obj.Name:lower():find("chest") or obj.Name:lower():find("coin") then
            local partAlvo = nil
            if obj:IsA("BasePart") then partAlvo = obj
            elseif obj.Parent:IsA("BasePart") then partAlvo = obj.Parent
            elseif obj.Parent:FindFirstChildOfClass("BasePart") then partAlvo = obj.Parent:FindFirstChildOfClass("BasePart")
            end
            
            if partAlvo and not ItensEscaneados[partAlvo.Name] then
                ItensEscaneados[partAlvo.Name] = partAlvo
                
                local ItemBtn = Instance.new("TextButton")
                ItemBtn.Size = UDim2.new(1, 0, 0, 24)
                ItemBtn.BackgroundColor3 = Color3.fromRGB(28, 28, 33)
                ItemBtn.Font = Enum.Font.Gotham
                ItemBtn.Text = "  📌 " .. partAlvo.Name
                ItemBtn.TextColor3 = Color3.fromRGB(230, 230, 230)
                ItemBtn.TextSize = 10
                ItemBtn.TextXAlignment = Enum.TextXAlignment.Left
                ItemBtn.Parent = ItemListFrame
                
                local BtnCorner = Instance.new("UICorner")
                BtnCorner.CornerRadius = UDim.new(0, 4)
                BtnCorner.Parent = ItemBtn
                
                ItemBtn.MouseButton1Click:Connect(function()
                    local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
                    if root and partAlvo and partAlvo.Parent then
                        root.CFrame = partAlvo.CFrame + Vector3.new(0, 3, 0)
                    end
                end)
                
                alturaCanvas = alturaCanvas + 28
                ItemListFrame.CanvasSize = UDim2.new(0, 0, 0, alturaCanvas)
            end
        end
    end
    self.Text = "Escolher Item [OK]"
end)

-- [[ 6. NOVO SISTEMA: TELEPORT PLAYER (ABRE LISTA DINÂMICA) ]]
local function limparListaPlayers()
    for _, child in pairs(PlayerListFrame:GetChildren()) do
        if child:IsA("TextButton") then child:Destroy() end
    end
    PlayerListFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
end

CriarBotao("Teleport Player", function(self)
    ItemListFrame.Visible = false
    PlayerListFrame.Visible = not PlayerListFrame.Visible
    if not PlayerListFrame.Visible then
        self.Text = "Teleport Player"
        return
    end
    
    self.Text = "Carregando..."
    limparListaPlayers()
    local alturaCanvas = 0
    
    -- Varre todos os players conectados para gerar os botões de teleporte
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LocalPlayer then
            local PBtn = Instance.new("TextButton")
            PBtn.Size = UDim2.new(1, 0, 0, 24)
            PBtn.BackgroundColor3 = Color3.fromRGB(28, 28, 33)
            PBtn.Font = Enum.Font.GothamSemibold
            PBtn.Text = "  👤 " .. p.Name
            PBtn.TextColor3 = Color3.fromRGB(240, 240, 240)
            PBtn.TextSize = 10
            PBtn.TextXAlignment = Enum.TextXAlignment.Left
            PBtn.Parent = PlayerListFrame
            
            local PBtnCorner = Instance.new("UICorner")
            PBtnCorner.CornerRadius = UDim.new(0, 4)
            PBtnCorner.Parent = PBtn
            
            -- Teleporta exatamente para trás do alvo (Costas) usando o LookVector invertido
            PBtn.MouseButton1Click:Connect(function()
                local meuRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
                local alvoRoot = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
                
                if meuRoot and alvoRoot then
                    pcall(function()
                        -- Coloca você a 3 studs atrás do player e olhando na mesma direção que ele
                        meuRoot.CFrame = alvoRoot.CFrame * CFrame.new(0, 0, 3)
                    end)
                end
            end)
            
            alturaCanvas = alturaCanvas + 28
            PlayerListFrame.CanvasSize = UDim2.new(0, 0, 0, alturaCanvas)
        end
    end
    self.Text = "Teleport Player [OK]"
end)

-- [[ MINIMIZAR ]]
local BotaoFechar = CriarBotao("Minimizar Menu", function()
    MainFrame.Visible = false
    ItemListFrame.Visible = false
    PlayerListFrame.Visible = false
    OpenButton.Visible = true
end)
BotaoFechar.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
