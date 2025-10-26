-- rhenzxp (LocalScript)
-- Coloque em StarterPlayer > StarterPlayerScripts ou em StarterGui (LocalScript)
local Players = game:GetService("Players")
local Lighting = game:GetService("Lighting")
local UserSettings = UserSettings() -- API do cliente
local GameSettings = UserSettings:GetService("UserGameSettings")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- função para criar GUI simples
local function createGui()
    local screenGui = Instance.new("ScreenGui")
    screenGui.Name = "rhenzxpGui"
    screenGui.ResetOnSpawn = false
    screenGui.Parent = playerGui

    local button = Instance.new("TextButton")
    button.Name = "rhenzButton"
    button.Size = UDim2.new(0, 160, 0, 40)
    button.Position = UDim2.new(0, 12, 0, 12)
    button.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    button.TextColor3 = Color3.fromRGB(255, 255, 255)
    button.BorderSizePixel = 0
    button.Text = "rhenzxp: Otimizar (OFF)"
    button.Font = Enum.Font.SourceSansSemibold
    button.TextSize = 18
    button.Parent = screenGui

    local info = Instance.new("TextLabel")
    info.Name = "InfoLabel"
    info.Size = UDim2.new(0, 300, 0, 60)
    info.Position = UDim2.new(0, 12, 0, 60)
    info.BackgroundTransparency = 0.6
    info.BackgroundColor3 = Color3.fromRGB(0,0,0)
    info.TextColor3 = Color3.fromRGB(255,255,255)
    info.TextWrapped = true
    info.Text = "Importante: não é possível reduzir o ping de outros jogadores. Este botão apenas aplica otimizações LOCAIS para melhorar desempenho no seu cliente."
    info.Font = Enum.Font.SourceSans
    info.TextSize = 14
    info.Parent = screenGui

    return button, info
end

local button, infoLabel = createGui()

-- Guardar estado original para poder reverter
local originalSettings = {
    qualityLevel = pcall(function() return GameSettings.VideoQualityLevel end) and GameSettings.VideoQualityLevel or nil,
    globalShadows = Lighting and Lighting.GlobalShadows or nil,
}

local optimized = false

local function applyOptimizations()
    -- Reduz nível de qualidade de vídeo (0..10 em geral; usar 1 como baixo)
    pcall(function()
        if GameSettings and GameSettings.SetQualityLevel then
            GameSettings:SetQualityLevel(1) -- nível baixo (padrão)
        end
    end)
    pcall(function()
        if Lighting then
            Lighting.GlobalShadows = false
            -- outras medidas possíveis:
            -- Lighting:FindFirstChild("Atmosphere") and Lighting.Atmosphere:Destroy() -- use com cuidado
        end
    end)
    -- Pode adicionar outras otimizações locais aqui, sempre respeitando as APIs do cliente
    optimized = true
    button.Text = "rhenzxp: Otimizar (ON)"
    infoLabel.Text = "Otimizações LOCAIS aplicadas. Isso melhora o desempenho no seu cliente. NÃO altera o ping de outros jogadores."
end

local function revertOptimizations()
    pcall(function()
        if GameSettings and originalSettings.qualityLevel then
            GameSettings:SetQualityLevel(originalSettings.qualityLevel)
        end
    end)
    pcall(function()
        if Lighting and originalSettings.globalShadows ~= nil then
            Lighting.GlobalShadows = originalSettings.globalShadows
        end
    end)
    optimized = false
    button.Text = "rhenzxp: Otimizar (OFF)"
    infoLabel.Text = "Otimizações revertidas."
end

button.MouseButton1Click:Connect(function()
    if not optimized then
        applyOptimizations()
    else
        revertOptimizations()
    end
end)
