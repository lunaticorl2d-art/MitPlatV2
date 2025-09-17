# Mit-- // MitPlat - Plataforma Delta seguindo o jogador
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer

-- Variáveis globais
local MitPlatEnabled = false
local Platform
local HumanoidRootPart
local Humanoid
local ExtraOffset = 2 -- altura inicial abaixo dos pés

-- Função para pegar personagem
local function getCharacter()
    local character = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
    HumanoidRootPart = character:WaitForChild("HumanoidRootPart")
    Humanoid = character:WaitForChild("Humanoid")
end

getCharacter()
LocalPlayer.CharacterAdded:Connect(getCharacter)

-- Função para criar plataforma
local function createPlatform()
    Platform = Instance.new("Part")
    Platform.Size = Vector3.new(8, 1, 8)
    Platform.Anchored = true
    Platform.CanCollide = true
    Platform.Material = Enum.Material.Neon
    Platform.TopSurface = Enum.SurfaceType.Smooth
    Platform.BottomSurface = Enum.SurfaceType.Smooth
    Platform.Parent = workspace

    local platformHeight = Platform.Size.Y / 2
    local humanoidHeight = Humanoid.HipHeight
    Platform.Position = HumanoidRootPart.Position - Vector3.new(0, humanoidHeight + platformHeight + ExtraOffset, 0)
end

-- Atualiza posição e cor da plataforma
RunService.RenderStepped:Connect(function()
    if MitPlatEnabled and Platform and HumanoidRootPart and Humanoid then
        local platformHeight = Platform.Size.Y / 2
        local humanoidHeight = Humanoid.HipHeight
        local targetY = HumanoidRootPart.Position.Y - humanoidHeight - platformHeight - ExtraOffset

        -- Atualiza a posição completa (X, Y, Z) do jogador
        Platform.Position = Vector3.new(
            HumanoidRootPart.Position.X,
            targetY,
            HumanoidRootPart.Position.Z
        )

        -- Cor automática
        local hue = tick() % 5 / 5
        Platform.Color = Color3.fromHSV(hue, 1, 1)
    end
end)

-- GUI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
ScreenGui.Name = "MitPlatGUI"

-- Botão MitPlat
local Button = Instance.new("TextButton")
Button.Size = UDim2.new(0, 150, 0, 50)
Button.Position = UDim2.new(0, 10, 1, -60)
Button.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
Button.Text = "MitPlat"
Button.TextSize = 22
Button.Font = Enum.Font.SourceSansBold
Button.Parent = ScreenGui

-- Letras mudando de cor
task.spawn(function()
    while true do
        for hue = 0,1,0.01 do
            Button.TextColor3 = Color3.fromHSV(hue,1,1)
            task.wait(0.03)
        end
    end
end)

Button.MouseButton1Click:Connect(function()
    MitPlatEnabled = not MitPlatEnabled
    if MitPlatEnabled then
        if not Platform then
            createPlatform()
        end
    else
        if Platform then
            Platform:Destroy()
            Platform = nil
        end
    end
end)

-- Painel de controle de altura
local Panel = Instance.new("Frame")
Panel.Size = UDim2.new(0, 200, 0, 80)
Panel.Position = UDim2.new(0, 200, 0, 100)
Panel.BackgroundColor3 = Color3.fromRGB(0,0,0)
Panel.BorderSizePixel = 0
Panel.Parent = ScreenGui

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1,0,0,25)
Title.Position = UDim2.new(0,0,0,0)
Title.BackgroundTransparency = 1
Title.Text = "Altura MitPlat"
Title.TextColor3 = Color3.fromRGB(0,255,0)
Title.Font = Enum.Font.SourceSansBold
Title.TextSize = 18
Title.Parent = Panel

local Slider = Instance.new("TextBox")
Slider.Size = UDim2.new(1,-20,0,30)
Slider.Position = UDim2.new(0,10,0,40)
Slider.PlaceholderText = tostring(ExtraOffset)
Slider.Text = tostring(ExtraOffset)
Slider.ClearTextOnFocus = false
Slider.BackgroundColor3 = Color3.fromRGB(25,25,25)
Slider.TextColor3 = Color3.fromRGB(0,255,0)
Slider.Font = Enum.Font.SourceSansBold
Slider.TextSize = 18
Slider.Parent = Panel

Slider.FocusLost:Connect(function()
    local value = tonumber(Slider.Text)
    if value then
        ExtraOffset = value
    else
        Slider.Text = tostring(ExtraOffset)
    end
end)

-- Função para arrastar painel
local dragging = false
local dragInput, dragStart, startPos

local function update(input)
    local delta = input.Position - dragStart
    Panel.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X,
                               startPos.Y.Scale, startPos.Y.Offset + delta.Y)
end

Panel.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = Panel.Position

        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

Panel.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement then
        dragInput = input
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        update(input)
    end
end)
