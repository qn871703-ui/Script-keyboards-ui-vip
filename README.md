-- Custom Mobile Touch UI for Roblox
-- Made for Infinite Yield style games

local Players = game:GetService("Players")
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Create ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "CustomMobileUI"
screenGui.ResetOnSpawn = false
screenGui.Parent = playerGui

-- Main Frame
local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(1, 0, 1, 0)
mainFrame.BackgroundTransparency = 1
mainFrame.Parent = screenGui

-- Left Movement Panel (WASD + SHIFT)
local movementFrame = Instance.new("Frame")
movementFrame.Size = UDim2.new(0.28, 0, 0.35, 0)
movementFrame.Position = UDim2.new(0.05, 0, 0.55, 0)
movementFrame.BackgroundTransparency = 0.65
movementFrame.BackgroundColor3 = Color3.fromRGB(10, 10, 30)
movementFrame.BorderSizePixel = 0
movementFrame.Parent = mainFrame

local movementCorner = Instance.new("UICorner")
movementCorner.CornerRadius = UDim.new(0, 18)
movementCorner.Parent = movementFrame

-- Button Creator Function
local function createButton(parent, text, position, size, color)
    local button = Instance.new("TextButton")
    button.Size = size or UDim2.new(0.3, 0, 0.3, 0)
    button.Position = position
    button.BackgroundColor3 = color or Color3.fromRGB(120, 60, 220)
    button.Text = text
    button.TextColor3 = Color3.new(1, 1, 1)
    button.TextScaled = true
    button.Font = Enum.Font.GothamBold
    button.Parent = parent
    
    -- Rounded corners
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 12)
    corner.Parent = button
    
    -- Neon stroke
    local stroke = Instance.new("UIStroke")
    stroke.Thickness = 2.5
    stroke.Color = Color3.fromRGB(200, 120, 255)
    stroke.Parent = button
    
    return button
end

-- Create WASD + SHIFT
createButton(movementFrame, "W", UDim2.new(0.35, 0, 0.05, 0))
createButton(movementFrame, "A", UDim2.new(0.05, 0, 0.38, 0))
createButton(movementFrame, "S", UDim2.new(0.35, 0, 0.38, 0))
createButton(movementFrame, "D", UDim2.new(0.65, 0, 0.38, 0))
createButton(movementFrame, "SHIFT", UDim2.new(0.2, 0, 0.72, 0), UDim2.new(0.6, 0, 0.22, 0), Color3.fromRGB(90, 40, 180))

-- Right Action Panel
local actionFrame = Instance.new("Frame")
actionFrame.Size = UDim2.new(0.22, 0, 0.32, 0)
actionFrame.Position = UDim2.new(0.73, 0, 0.58, 0)
actionFrame.BackgroundTransparency = 0.65
actionFrame.BackgroundColor3 = Color3.fromRGB(10, 10, 30)
actionFrame.BorderSizePixel = 0
actionFrame.Parent = mainFrame

local actionCorner = Instance.new("UICorner")
actionCorner.CornerRadius = UDim.new(0, 18)
actionCorner.Parent = actionFrame

-- Action Buttons
createButton(actionFrame, "E", UDim2.new(0.1, 0, 0.1, 0), UDim2.new(0.8, 0, 0.35, 0))
createButton(actionFrame, "JUMP", UDim2.new(0.1, 0, 0.55, 0), UDim2.new(0.8, 0, 0.35, 0), Color3.fromRGB(100, 200, 100))

print("✅ Custom Mobile UI Loaded Successfully!") 
