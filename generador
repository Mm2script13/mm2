-- [[ MM2 UNIFIED SPAWNER - EDICIÓN DARK ROJO & MORADO ]] --

local UIS = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")
local Player = game.Players.LocalPlayer

-- 📌 GUI PRINCIPAL
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "MM2_Unified_Spawner"
screenGui.Parent = CoreGui

-- 🔔 NOTIFICACIÓN
local notificationFrame = Instance.new("Frame")
notificationFrame.Size = UDim2.new(0.4, 0, 0.08, 0)
notificationFrame.Position = UDim2.new(0.3, 0, 1.1, 0)
notificationFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15) -- Más oscuro
notificationFrame.BackgroundTransparency = 0.1 -- Menos transparente
notificationFrame.BorderSizePixel = 0
notificationFrame.Parent = screenGui
notificationFrame.Visible = false

local notificationUICorner = Instance.new("UICorner")
notificationUICorner.CornerRadius = UDim.new(0.2, 0)
notificationUICorner.Parent = notificationFrame

local notificationGradient = Instance.new("UIGradient")
notificationGradient.Color = ColorSequence.new{
    ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 0, 0)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(150, 0, 255))
}
notificationGradient.Parent = notificationFrame

local notificationText = Instance.new("TextLabel")
notificationText.Size = UDim2.new(1, 0, 1, 0)
notificationText.BackgroundTransparency = 1
notificationText.TextColor3 = Color3.fromRGB(255, 255, 255)
notificationText.TextSize = 20
notificationText.Font = Enum.Font.GothamBold
notificationText.TextScaled = true
notificationText.Parent = notificationFrame

local function showNotification(message)
    notificationText.Text = utf8.char(0x26A1) .. " " .. message
    notificationFrame.Visible = true
    notificationFrame:TweenPosition(UDim2.new(0.3, 0, 0.85, 0), "Out", "Quad", 0.5, true)
    task.wait(2.5)
    notificationFrame:TweenPosition(UDim2.new(0.3, 0, 1.1, 0), "Out", "Quad", 0.5, true)
    task.wait(0.5)
    notificationFrame.Visible = false
end

-- 📌 VENTANA PRINCIPAL (FONDO OSCURECIDO)
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0.35, 0, 0.52, 0)
frame.Position = UDim2.new(0.325, 0, 0.275, 0)
frame.BackgroundColor3 = Color3.fromRGB(10, 10, 10) -- Negro casi total
frame.BackgroundTransparency = 0.05 -- Casi nada de transparencia para que se vea bien oscuro
frame.BorderSizePixel = 0
frame.Parent = screenGui

local frameShadow = Instance.new("ImageLabel")
frameShadow.Size = UDim2.new(1, 40, 1, 40) -- Sombra un poco más grande
frameShadow.Position = UDim2.new(0, -20, 0, -20)
frameShadow.BackgroundTransparency = 1
frameShadow.Image = "rbxassetid://1316045217"
frameShadow.ImageColor3 = Color3.fromRGB(0, 0, 0)
frameShadow.ImageTransparency = 0.4
frameShadow.ScaleType = Enum.ScaleType.Slice
frameShadow.SliceCenter = Rect.new(10,10,118,118)
frameShadow.ZIndex = 0
frameShadow.Parent = frame

Instance.new("UICorner", frame).CornerRadius = UDim.new(0.1, 0)

-- TÍTULO ANIMADO
local textLabel = Instance.new("TextLabel")
textLabel.Size = UDim2.new(1, 0, 0.2, 0)
textLabel.BackgroundTransparency = 1
textLabel.Text = "MM2 Spawner " .. utf8.char(0x1F52A)
textLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
textLabel.TextSize = 26
textLabel.Font = Enum.Font.GothamBold
textLabel.Parent = frame

local titleGradient = Instance.new("UIGradient")
titleGradient.Color = ColorSequence.new{
    ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 0, 0)),
    ColorSequenceKeypoint.new(0.5, Color3.fromRGB(200, 0, 255)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(100, 0, 255))
}
titleGradient.Parent = textLabel

-- 📌 BARRA DE CARGA
local loadingBarBackground = Instance.new("Frame")
loadingBarBackground.Size = UDim2.new(0.8, 0, 0.05, 0)
loadingBarBackground.Position = UDim2.new(0.1, 0, 0.85, 0)
loadingBarBackground.BackgroundColor3 = Color3.fromRGB(5, 5, 5) -- Fondo de barra más oscuro
loadingBarBackground.BorderSizePixel = 0
loadingBarBackground.Parent = frame
Instance.new("UICorner", loadingBarBackground).CornerRadius = UDim.new(1, 0)

local loadingBarFill = Instance.new("Frame")
loadingBarFill.Size = UDim2.new(0, 0, 1, 0)
loadingBarFill.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
loadingBarFill.BorderSizePixel = 0
loadingBarFill.Parent = loadingBarBackground
Instance.new("UICorner", loadingBarFill).CornerRadius = UDim.new(1, 0)

local barGradient = titleGradient:Clone()
barGradient.Parent = loadingBarFill

-- Animación de Rotación
task.spawn(function()
    while true do
        for i = 0, 360, 2 do
            titleGradient.Rotation = i
            barGradient.Rotation = i
            task.wait(0.03)
        end
    end
end)

-- 📌 INPUTS
local itemTextBox = Instance.new("TextBox")
itemTextBox.Size = UDim2.new(0.8, 0, 0.18, 0)
itemTextBox.Position = UDim2.new(0.1, 0, 0.28, 0)
itemTextBox.BackgroundColor3 = Color3.fromRGB(25, 25, 25) -- TextBox más oscuro
itemTextBox.PlaceholderText = "Enter item name"
itemTextBox.TextColor3 = Color3.fromRGB(255, 255, 255)
itemTextBox.TextSize = 20
itemTextBox.Font = Enum.Font.Gotham
itemTextBox.Parent = frame
Instance.new("UICorner", itemTextBox).CornerRadius = UDim.new(0.1, 0)

local spawnButton = Instance.new("TextButton")
spawnButton.Size = UDim2.new(0.8, 0, 0.18, 0)
spawnButton.Position = UDim2.new(0.1, 0, 0.55, 0)
spawnButton.BackgroundColor3 = Color3.fromRGB(25, 25, 25) -- Botón más oscuro
spawnButton.Text = "Spawn " .. utf8.char(0x1F4E6)
spawnButton.TextSize = 20
spawnButton.TextColor3 = Color3.fromRGB(255, 255, 255)
spawnButton.Font = Enum.Font.Gotham
spawnButton.Parent = frame
Instance.new("UICorner", spawnButton).CornerRadius = UDim.new(0.1, 0)

-- 📌 LISTA DE ITEMS
local PlayerData = require(game:GetService("ReplicatedStorage").Modules.ProfileData)
local PlayerWeapons = PlayerData.Weapons

local itemList = {
    EvergunChroma = "TreeGun2023Chroma", EvergreenChroma = "TreeKnife2023Chroma", TravelerGunChroma = "TravelerGunChroma", BaubleChroma = "BaubleChroma", 
    ConstellationChroma = "ConstellationChroma", VampireGunChroma = "VampireGunChroma", AlienbeamChroma = "UFOKnifeChroma", RaygunChroma = "RaygunChroma", 
    SunriseChroma = "SunsetGunChroma", SunsetChroma = "SunsetKnifeChroma", SnowcannonChroma = "SnowcannonChroma", SnowDaggerChroma = "SnowDaggerChroma", 
    SnowstormChroma = "SnowstormChroma", BlizzardChroma = "BlizzardChroma", TreatChroma = "TreatChroma", SweetChroma = "SweetChroma", OrnamentChroma = "BaubleKnifeChroma", 
    IcecreamChroma = "IcecreamChroma", SandsChroma = "SandsChroma", BeachyChroma = "BeachyChroma", Gingerscope = "Gingerscope", Celestial = "Celestial", VampireAxe = "VampireAxe",
    Harvester = "Harvester", Icepiercer = "Icepiercer", Emberbow = "Emberbow", EmberbowChroma = "EmberbowChroma", Emberscythe = "Emberscythe", EmberscytheChroma = "EmberscytheChroma", 
    Immortal = "ImmortalChroma", Mortal = "Mortal", MortalChroma = "MortalChroma", Embersickle = "Embersickle", EmbersickleChroma = "EmbersickleChroma", 
    WatergunChroma = "WatergunChroma", HeartWandChroma =  "HeartWandChroma", Evergun = "TreeGun2023", Evergreen = "TreeKnife2023", Constellation = "Constellation", Alienbeam = "UFOKnife", 
    Raygun = "Raygun", Turkey = "Turkey2023", VampireGun = "VampireGun", Darksword = "Darksword", Darkshot = "Darkshot", Sakura = "Sakura_K", Blossom = "Blossom_G", Bauble = "Bauble", 
    Snowcannon = "Snowcannon", Sunrise = "SunsetGun", Sunset = "SunsetKnife", Soul = "WraithGun", Spirit = "WraithKnife", HeartWand = "HeartWand", Flora = "Flora", Bloom = "Bloom", 
    Rainbow = "Rainbow_K", RainbowGun = "Rainbow_G", XenoGun = "XenoGun", XenoKnife = "XenoKnife", Blizzard = "Blizzard", Snowstorm = "Snowstorm", SnowDagger = "SnowDagger", Treat = "Treat", Sweet = "Sweet",
    Bat = "Zombiebat", Watergun = "Watergun", Ornament = "BaubleKnife"
}

-- 📌 LÓGICA DE SPAWN
spawnButton.MouseButton1Click:Connect(function()
    local inputName = itemTextBox.Text
    local internalName = itemList[inputName]

    if internalName then
        PlayerWeapons.Owned[internalName] = (PlayerWeapons.Owned[internalName] or 0) + 1
        showNotification("✅ Generating: " .. internalName)

        loadingBarFill.Size = UDim2.new(0, 0, 1, 0)
        loadingBarFill:TweenSize(UDim2.new(1, 0, 1, 0), "Out", "Linear", 1.5)

        task.wait(1.5)

        if Player.Character then
            Player.Character:BreakJoints()
        end
        loadingBarFill.Size = UDim2.new(0, 0, 1, 0)
    else
        showNotification("❌ Item not found.")
    end
end)

-- 📌 SISTEMA DE ARRASTRE
local dragging, dragInput, dragStart, startPos
frame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = frame.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then dragging = false end
        end)
    end
end)
UIS.InputChanged:Connect(function(input)
    if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - dragStart
        frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)
