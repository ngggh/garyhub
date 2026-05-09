# garyhub
nope
-- Gary Hub - Natural Disaster Survival Test Script
local player = game.Players.LocalPlayer
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")
local HttpService = game:GetService("HttpService")

-- Variables
local invisible = false
local noclip = false
local noclipConnection
local espEnabled = false
local espObjects = {}
local speedHackMultiplier = 1
local antiAfkEnabled = false
local antiAfkConnection

-- Load Infinite Yield
local function loadInfiniteYield()
    local success, result = pcall(function()
        if not getgenv().infiniteYieldLoaded then
            loadstring(game:HttpGet("https://raw.githubusercontent.com/EdgeIY/infiniteyield/master/source"))()
            getgenv().infiniteYieldLoaded = true
        end
    end)
end

-- Create UI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Parent = CoreGui
ScreenGui.Name = "GaryHub"
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

-- Main container with smoother shadow
local MainContainer = Instance.new("Frame")
MainContainer.Size = UDim2.new(0, 340, 0, 420)
MainContainer.Position = UDim2.new(0.3, 0, 0.2, 0)
MainContainer.BackgroundTransparency = 1
MainContainer.Parent = ScreenGui

-- Shadow effect
local Shadow = Instance.new("Frame")
Shadow.Size = UDim2.new(1, 8, 1, 8)
Shadow.Position = UDim2.new(0, -4, 0, -4)
Shadow.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
Shadow.BackgroundTransparency = 0.6
Shadow.BorderSizePixel = 0
Shadow.ZIndex = -1
Shadow.Parent = MainContainer

local ShadowCorner = Instance.new("UICorner")
ShadowCorner.CornerRadius = UDim.new(0, 12)
ShadowCorner.Parent = Shadow

-- Main Frame
local Main = Instance.new("Frame")
Main.Size = UDim2.new(1, 0, 1, 0)
Main.BackgroundColor3 = Color3.fromRGB(18, 18, 25)
Main.BorderSizePixel = 0
Main.Parent = MainContainer

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 10)
MainCorner.Parent = Main

-- Animated gradient border
local GradientBorder = Instance.new("Frame")
GradientBorder.Size = UDim2.new(1, 4, 1, 4)
GradientBorder.Position = UDim2.new(0, -2, 0, -2)
GradientBorder.BackgroundColor3 = Color3.fromRGB(120, 60, 255)
GradientBorder.BackgroundTransparency = 0.4
GradientBorder.BorderSizePixel = 0
GradientBorder.ZIndex = 0
GradientBorder.Parent = Main

local GradientCorner = Instance.new("UICorner")
GradientCorner.CornerRadius = UDim.new(0, 11)
GradientCorner.Parent = GradientBorder

-- Title Bar
local TitleBar = Instance.new("Frame")
TitleBar.Size = UDim2.new(1, 0, 0, 45)
TitleBar.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
TitleBar.BorderSizePixel = 0
TitleBar.Parent = Main

local TitleCorner = Instance.new("UICorner")
TitleCorner.CornerRadius = UDim.new(0, 10)
TitleCorner.Parent = TitleBar

local TitleBottomCover = Instance.new("Frame")
TitleBottomCover.Size = UDim2.new(1, 0, 0, 20)
TitleBottomCover.Position = UDim2.new(0, 0, 0, 35)
TitleBottomCover.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
TitleBottomCover.BorderSizePixel = 0
TitleBottomCover.Parent = TitleBar

-- Logo
local LogoIcon = Instance.new("Frame")
LogoIcon.Size = UDim2.new(0, 32, 0, 32)
LogoIcon.Position = UDim2.new(0, 12, 0, 7)
LogoIcon.BackgroundColor3 = Color3.fromRGB(140, 60, 255)
LogoIcon.BorderSizePixel = 0
LogoIcon.Parent = TitleBar

local LogoCorner = Instance.new("UICorner")
LogoCorner.CornerRadius = UDim.new(0, 8)
LogoCorner.Parent = LogoIcon

local LogoText = Instance.new("TextLabel")
LogoText.Size = UDim2.new(1, 0, 1, 0)
LogoText.BackgroundTransparency = 1
LogoText.Text = "GH"
LogoText.TextColor3 = Color3.fromRGB(255, 255, 255)
LogoText.TextSize = 18
LogoText.Font = Enum.Font.GothamBlack
LogoText.Parent = LogoIcon

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(0, 200, 1, 0)
Title.Position = UDim2.new(0, 55, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "Gary Hub"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.TextSize = 18
Title.Font = Enum.Font.GothamBold
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = TitleBar

-- Control buttons group
local CloseButton = Instance.new("TextButton")
CloseButton.Size = UDim2.new(0, 28, 0, 28)
CloseButton.Position = UDim2.new(1, -38, 0, 9)
CloseButton.BackgroundColor3 = Color3.fromRGB(255, 65, 65)
CloseButton.BorderSizePixel = 0
CloseButton.Text = "✕"
CloseButton.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseButton.TextSize = 14
CloseButton.Font = Enum.Font.GothamBold
CloseButton.ZIndex = 2
CloseButton.Parent = TitleBar

local CloseCorner = Instance.new("UICorner")
CloseCorner.CornerRadius = UDim.new(0, 14)
CloseCorner.Parent = CloseButton

CloseButton.MouseEnter:Connect(function()
    TweenService:Create(CloseButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(255, 100, 100)}):Play()
end)
CloseButton.MouseLeave:Connect(function()
    TweenService:Create(CloseButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(255, 65, 65)}):Play()
end)
CloseButton.MouseButton1Click:Connect(function()
    MainContainer.Visible = false
end)

local MinimizeButton = Instance.new("TextButton")
MinimizeButton.Size = UDim2.new(0, 28, 0, 28)
MinimizeButton.Position = UDim2.new(1, -71, 0, 9)
MinimizeButton.BackgroundColor3 = Color3.fromRGB(55, 55, 70)
MinimizeButton.BorderSizePixel = 0
MinimizeButton.Text = "—"
MinimizeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
MinimizeButton.TextSize = 14
MinimizeButton.Font = Enum.Font.GothamBold
MinimizeButton.ZIndex = 2
MinimizeButton.Parent = TitleBar

local MinimizeCorner = Instance.new("UICorner")
MinimizeCorner.CornerRadius = UDim.new(0, 14)
MinimizeCorner.Parent = MinimizeButton

MinimizeButton.MouseEnter:Connect(function()
    TweenService:Create(MinimizeButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(75, 75, 95)}):Play()
end)
MinimizeButton.MouseLeave:Connect(function()
    TweenService:Create(MinimizeButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(55, 55, 70)}):Play()
end)

local minimized = false
MinimizeButton.MouseButton1Click:Connect(function()
    minimized = not minimized
    if minimized then
        TweenService:Create(MainContainer, TweenInfo.new(0.3, Enum.EasingStyle.Quart), {Size = UDim2.new(0, 340, 0, 45)}):Play()
    else
        TweenService:Create(MainContainer, TweenInfo.new(0.3, Enum.EasingStyle.Quart), {Size = UDim2.new(0, 340, 0, 420)}):Play()
    end
end)

-- Dragging with smooth update
local dragging = false
local dragInput, dragStart, startPos

TitleBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = MainContainer.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

MainContainer.InputChanged:Connect(function(input)
    if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - dragStart
        MainContainer.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

-- Scrollable content area
local ScrollingFrame = Instance.new("ScrollingFrame")
ScrollingFrame.Size = UDim2.new(1, 0, 1, -45)
ScrollingFrame.Position = UDim2.new(0, 0, 0, 45)
ScrollingFrame.BackgroundTransparency = 1
ScrollingFrame.BorderSizePixel = 0
ScrollingFrame.ScrollBarThickness = 4
ScrollingFrame.ScrollBarImageColor3 = Color3.fromRGB(140, 60, 255)
ScrollingFrame.ScrollBarImageTransparency = 0.4
ScrollingFrame.Parent = Main

local UIListLayout = Instance.new("UIListLayout")
UIListLayout.Padding = UDim.new(0, 8)
UIListLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
UIListLayout.SortOrder = Enum.SortOrder.LayoutOrder
UIListLayout.Parent = ScrollingFrame

local contentHeight = 600
ScrollingFrame.CanvasSize = UDim2.new(0, 0, 0, contentHeight)

-- Category label with icon
local function CreateCategory(text, order)
    local Category = Instance.new("Frame")
    Category.Size = UDim2.new(1, -0, 0, 28)
    Category.BackgroundTransparency = 1
    Category.LayoutOrder = order
    Category.Parent = ScrollingFrame
    
    local CategoryLabel = Instance.new("TextLabel")
    CategoryLabel.Size = UDim2.new(1, -30, 1, 0)
    CategoryLabel.Position = UDim2.new(0, 15, 0, 0)
    CategoryLabel.BackgroundTransparency = 1
    CategoryLabel.Text = text
    CategoryLabel.TextColor3 = Color3.fromRGB(160, 80, 255)
    CategoryLabel.TextSize = 12
    CategoryLabel.Font = Enum.Font.GothamBold
    CategoryLabel.TextXAlignment = Enum.TextXAlignment.Left
    CategoryLabel.Parent = Category
    
    local CatAccent = Instance.new("Frame")
    CatAccent.Size = UDim2.new(1, -30, 0, 1)
    CatAccent.Position = UDim2.new(0, 15, 1, -1)
    CatAccent.BackgroundColor3 = Color3.fromRGB(140, 60, 255)
    CatAccent.BackgroundTransparency = 0.6
    CatAccent.BorderSizePixel = 0
    CatAccent.Parent = Category
    
    return Category
end

-- Enhanced button with icon
local function CreateButton(text, order, callback, defaultColor)
    local color = defaultColor or Color3.fromRGB(38, 38, 50)
    
    local ButtonFrame = Instance.new("Frame")
    ButtonFrame.Size = UDim2.new(1, -30, 0, 38)
    ButtonFrame.BackgroundTransparency = 1
    ButtonFrame.LayoutOrder = order
    ButtonFrame.Parent = ScrollingFrame
    
    local Button = Instance.new("TextButton")
    Button.Size = UDim2.new(1, 0, 1, 0)
    Button.BackgroundColor3 = color
    Button.BorderSizePixel = 0
    Button.Text = ""
    Button.Parent = ButtonFrame
    
    local ButtonInner = Instance.new("UICorner")
    ButtonInner.CornerRadius = UDim.new(0, 7)
    ButtonInner.Parent = Button
    
    local Accent = Instance.new("Frame")
    Accent.Size = UDim2.new(0, 3, 1, 0)
    Accent.BackgroundColor3 = Color3.fromRGB(150, 70, 255)
    Accent.BorderSizePixel = 0
    Accent.Parent = Button
    
    local AccentCorner = Instance.new("UICorner")
    AccentCorner.CornerRadius = UDim.new(0, 7)
    AccentCorner.Parent = Accent
    
    local ButtonText = Instance.new("TextLabel")
    ButtonText.Size = UDim2.new(1, -15, 1, 0)
    ButtonText.Position = UDim2.new(0, 12, 0, 0)
    ButtonText.BackgroundTransparency = 1
    ButtonText.Text = text
    ButtonText.TextColor3 = Color3.fromRGB(220, 220, 235)
    ButtonText.TextSize = 13
    ButtonText.Font = Enum.Font.GothamMedium
    ButtonText.TextXAlignment = Enum.TextXAlignment.Left
    ButtonText.Parent = Button
    
    -- Smooth hover animations
    local hoverTween
    Button.MouseEnter:Connect(function()
        if hoverTween then hoverTween:Cancel() end
        hoverTween = TweenService:Create(Button, TweenInfo.new(0.15), {BackgroundColor3 = Color3.fromRGB(55, 55, 72)}):Play()
        TweenService:Create(Accent, TweenInfo.new(0.15), {BackgroundColor3 = Color3.fromRGB(200, 110, 255)}):Play()
        TweenService:Create(ButtonText, TweenInfo.new(0.15), {TextColor3 = Color3.fromRGB(255, 255, 255)}):Play()
    end)
    
    Button.MouseLeave:Connect(function()
        if hoverTween then hoverTween:Cancel() end
        hoverTween = TweenService:Create(Button, TweenInfo.new(0.15), {BackgroundColor3 = color}):Play()
        TweenService:Create(Accent, TweenInfo.new(0.15), {BackgroundColor3 = Color3.fromRGB(150, 70, 255)}):Play()
        TweenService:Create(ButtonText, TweenInfo.new(0.15), {TextColor3 = Color3.fromRGB(220, 220, 235)}):Play()
    end)
    
    Button.MouseButton1Click:Connect(function()
        -- Ripple effect
        callback(Button, Accent, ButtonText)
    end)
    
    return Button, Accent, ButtonText
end

-- ===== FUNCTIONS =====

-- Noclip
local function startNoclip()
    noclip = true
    noclipConnection = RunService.Stepped:Connect(function()
        if noclip and player.Character then
            for _, part in pairs(player.Character:GetDescendants()) do
                if part:IsA("BasePart") and part.CanCollide == true then
                    part.CanCollide = false
                end
            end
        end
    end)
end

local function stopNoclip()
    noclip = false
    if noclipConnection then noclipConnection:Disconnect() end
    if player.Character then
        for _, part in pairs(player.Character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.CanCollide = true
            end
        end
    end
end

-- Invisibility with smooth transition
local function toggleInvisibility()
    invisible = not invisible
    local char = player.Character
    if not char then return end
    
    local targetTransparency = invisible and 0.99 or 0
    
    for _, part in pairs(char:GetDescendants()) do
        if part:IsA("BasePart") then
            TweenService:Create(part, TweenInfo.new(0.2), {Transparency = targetTransparency}):Play()
        end
        if part:IsA("Decal") then
            TweenService:Create(part, TweenInfo.new(0.2), {Transparency = targetTransparency}):Play()
        end
    end
end

-- Teleport
local function teleportToMouse()
    local char = player.Character
    if not char or not char.HumanoidRootPart then return end
    local mouse = player:GetMouse()
    local target = mouse.Hit.Position
    char:MoveTo(target + Vector3.new(0, 3, 0))
end

-- Teleport to random player
local function teleportToPlayer()
    local char = player.Character
    if not char or not char.HumanoidRootPart then return end
    local players = game.Players:GetPlayers()
    local target = nil
    for _, p in pairs(players) do
        if p ~= player and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
            target = p
            break
        end
    end
    if target then
        char:MoveTo(target.Character.HumanoidRootPart.Position)
    end
end

-- ESP
local function toggleESP()
    espEnabled = not espEnabled
    
    if espEnabled then
        for _, targetPlayer in pairs(game.Players:GetPlayers()) do
            if targetPlayer ~= player then
                local function createESP(char)
                    local highlight = Instance.new("Highlight")
                    highlight.Name = "GaryESP"
                    highlight.FillColor = Color3.fromRGB(255, 50, 50)
                    highlight.FillTransparency = 0.5
                    highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
                    highlight.OutlineTransparency = 0
                    highlight.Parent = char
                    table.insert(espObjects, highlight)
                end
                
                if targetPlayer.Character then
                    createESP(targetPlayer.Character)
                end
                
                targetPlayer.CharacterAdded:Connect(function(char)
                    if espEnabled then
                        createESP(char)
                    end
                end)
            end
        end
    else
        for _, obj in pairs(espObjects) do
            if obj then obj:Destroy() end
        end
        espObjects = {}
    end
end

-- Speed Hack
local function setSpeed(multiplier)
    speedHackMultiplier = multiplier
    if player.Character and player.Character:FindFirstChild("Humanoid") then
        player.Character.Humanoid.WalkSpeed = 16 * multiplier
    end
end

-- Anti AFK
local function toggleAntiAFK()
    antiAfkEnabled = not antiAfkEnabled
    
    if antiAfkEnabled then
        local VirtualUser = game:GetService("VirtualUser")
        antiAfkConnection = RunService.Heartbeat:Connect(function()
            VirtualUser:CaptureController()
            VirtualUser:ClickButton2(Vector2.new())
        end)
    else
        if antiAfkConnection then
            antiAfkConnection:Disconnect()
        end
    end
end

-- Infinite Jump
local infiniteJumpEnabled = false
local function toggleInfiniteJump()
    infiniteJumpEnabled = not infiniteJumpEnabled
    
    if infiniteJumpEnabled then
        UIS.JumpRequest:Connect(function()
            if infiniteJumpEnabled and player.Character and player.Character:FindFirstChild("Humanoid") then
                player.Character.Humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
            end
        end)
    end
end

-- ===== CREATE UI ELEMENTS =====
local layoutOrder = 1

-- Movement Category
CreateCategory("🎮 MOVEMENT", layoutOrder)
layoutOrder += 1

local flyActive = false
CreateButton("✈️  Fly System", layoutOrder, function(btn, accent, textLabel)
    flyActive = not flyActive
    if flyActive then
        pcall(function()
            loadstring(game:HttpGet("https://raw.githubusercontent.com/XNEOFF/FlyGuiV3/main/FlyGuiV3.txt"))()
        end)
        btn.BackgroundColor3 = Color3.fromRGB(90, 30, 170)
        accent.BackgroundColor3 = Color3.fromRGB(0, 255, 140)
        textLabel.Text = "✈️  Fly System [ON]"
    else
        btn.BackgroundColor3 = Color3.fromRGB(38, 38, 50)
        accent.BackgroundColor3 = Color3.fromRGB(150, 70, 255)
        textLabel.Text = "✈️  Fly System"
    end
end)
layoutOrder += 1

CreateButton("🔮  Teleport to Mouse", layoutOrder, function()
    teleportToMouse()
end)
layoutOrder += 1

CreateButton("👤  Teleport to Player", layoutOrder, function()
    teleportToPlayer()
end)
layoutOrder += 1

local invisActive = false
CreateButton("👁️  Invisibility", layoutOrder, function(btn, accent, textLabel)
    toggleInvisibility()
    invisActive = not invisActive
    if invisActive then
        btn.BackgroundColor3 = Color3.fromRGB(90, 30, 170)
        accent.BackgroundColor3 = Color3.fromRGB(0, 255, 140)
        textLabel.Text = "👁️  Invisibility [ON]"
    else
        btn.BackgroundColor3 = Color3.fromRGB(38, 38, 50)
        accent.BackgroundColor3 = Color3.fromRGB(150, 70, 255)
        textLabel.Text = "👁️  Invisibility"
    end
end)
layoutOrder += 1

-- Utility Category
CreateCategory("🔧 UTILITY", layoutOrder)
layoutOrder += 1

local noclipActive = false
CreateButton("🚀  Noclip", layoutOrder, function(btn, accent, textLabel)
    if not noclip then
        startNoclip()
        noclipActive = true
        btn.BackgroundColor3 = Color3.fromRGB(90, 30, 170)
        accent.BackgroundColor3 = Color3.fromRGB(0, 255, 140)
        textLabel.Text = "🚀  Noclip [ON]"
    else
        stopNoclip()
        noclipActive = false
        btn.BackgroundColor3 = Color3.fromRGB(38, 38, 50)
        accent.BackgroundColor3 = Color3.fromRGB(150, 70, 255)
        textLabel.Text = "🚀  Noclip"
    end
end)
layoutOrder += 1

local espActive = false
CreateButton("🎯  Player ESP", layoutOrder, function(btn, accent, textLabel)
    toggleESP()
    espActive = not espActive
    if espActive then
        btn.BackgroundColor3 = Color3.fromRGB(90, 30, 170)
        accent.BackgroundColor3 = Color3.fromRGB(0, 255, 140)
        textLabel.Text = "🎯  Player ESP [ON]"
    else
        btn.BackgroundColor3 = Color3.fromRGB(38, 38, 50)
        accent.BackgroundColor3 = Color3.fromRGB(150, 70, 255)
        textLabel.Text = "🎯  Player ESP"
    end
end)
layoutOrder += 1

CreateButton("⚡  Load Infinite Yield", layoutOrder, function()
    loadInfiniteYield()
end, Color3.fromRGB(45, 35, 60))
layoutOrder += 1

CreateButton("📜  Anti-AFK", layoutOrder, function(btn, accent, textLabel)
    toggleAntiAFK()
    if antiAfkEnabled then
        btn.BackgroundColor3 = Color3.fromRGB(90, 30, 170)
        accent.BackgroundColor3 = Color3.fromRGB(0, 255, 140)
        textLabel.Text = "📜  Anti-AFK [ON]"
    else
        btn.BackgroundColor3 = Color3.fromRGB(38, 38, 50)
        accent.BackgroundColor3 = Color3.fromRGB(150, 70, 255)
        textLabel.Text = "📜  Anti-AFK"
    end
end)
layoutOrder += 1

CreateButton("🦘  Infinite Jump", layoutOrder, function(btn, accent, textLabel)
    toggleInfiniteJump()
    if infiniteJumpEnabled then
        btn.BackgroundColor3 = Color3.fromRGB(90, 30, 170)
        accent.BackgroundColor3 = Color3.fromRGB(0, 255, 140)
        textLabel.Text = "🦘  Infinite Jump [ON]"
    else
        btn.BackgroundColor3 = Color3.fromRGB(38, 38, 50)
        accent.BackgroundColor3 = Color3.fromRGB(150, 70, 255)
        textLabel.Text = "🦘  Infinite Jump"
    end
end)
layoutOrder += 1

-- Speed Category
CreateCategory("⚡ SPEED HACK", layoutOrder)
layoutOrder += 1

local speeds = {
    {text = "🐌  1x (Normal)", value = 1},
    {text = "🏃  2x Speed", value = 2},
    {text = "💨  4x Speed", value = 4},
    {text = "⚡  8x Speed", value = 8},
    {text = "🚀  16x Speed", value = 16}
}

for _, speedData in pairs(speeds) do
    CreateButton(speedData.text, layoutOrder, function(btn)
        setSpeed(speedData.value)
    end)
    layoutOrder += 1
end

-- Player List Category
if #game.Players:GetPlayers() > 1 then
    CreateCategory("👥 PLAYER LIST", layoutOrder)
    layoutOrder += 1
    
    for _, targetPlayer in pairs(game.Players:GetPlayers()) do
        if targetPlayer ~= player then
            CreateButton("🎮  " .. targetPlayer.Name, layoutOrder, function()
                teleportToPlayer()
            end)
            layoutOrder += 1
        end
    end
end

-- Update canvas size
ScrollingFrame.CanvasSize = UDim2.new(0, 0, 0, layoutOrder * 46)

-- ===== KEYBINDS =====
UIS.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    
    if input.KeyCode == Enum.KeyCode.F3 then
        MainContainer.Visible = not MainContainer.Visible
    elseif input.KeyCode == Enum.KeyCode.T then
        teleportToMouse()
    elseif input.KeyCode == Enum.KeyCode.H then
        teleportToPlayer()
    elseif input.KeyCode == Enum.KeyCode.G then
        toggleInvisibility()
    elseif input.KeyCode == Enum.KeyCode.V then
        if not noclip then startNoclip() else stopNoclip() end
    end
end)

-- Smooth notification
local function showNotification(text)
    local notif = Instance.new("Frame")
    notif.Size = UDim2.new(0, 0, 0, 40)
    notif.Position = UDim2.new(0.5, 0, 0, 20)
    notif.BackgroundColor3 = Color3.fromRGB(25, 25, 38)
    notif.BorderSizePixel = 0
    notif.ClipsDescendants = true
    notif.Parent = ScreenGui
    
    local notifCorner = Instance.new("UICorner")
    notifCorner.CornerRadius = UDim.new(0, 8)
    notifCorner.Parent = notif
    
    local notifAccent = Instance.new("Frame")
    notifAccent.Size = UDim2.new(1, 0, 0, 3)
    notifAccent.BackgroundColor3 = Color3.fromRGB(140, 60, 255)
    notifAccent.BorderSizePixel = 0
    notifAccent.Parent = notif
    
    local notifText = Instance.new("TextLabel")
    notifText.Size = UDim2.new(1, -20, 1, -3)
    notifText.Position = UDim2.new(0, 10, 0, 3)
    notifText.BackgroundTransparency = 1
    notifText.Text = text
    notifText.TextColor3 = Color3.fromRGB(255, 255, 255)
    notifText.TextSize = 13
    notifText.Font = Enum.Font.GothamMedium
    notifText.Parent = notif
    
    -- Animate in
    TweenService:Create(notif, TweenInfo.new(0.3, Enum.EasingStyle.Back), {Size = UDim2.new(0, 220, 0, 40), Position = UDim2.new(0.5, -110, 0, 20)}):Play()
    
    -- Wait and animate out
    task.wait(2)
    local fadeTween = TweenService:Create(notif, TweenInfo.new(0.3), {Position = UDim2.new(0.5, -110, 0, -40)})
    fadeTween:Play()
    fadeTween.Completed:Connect(function()
        notif:Destroy()
    end)
end

showNotification("⚡ Gary Hub Loaded Successfully")
