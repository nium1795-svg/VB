local Players = game:GetService("Players")
local Player = Players.LocalPlayer
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "VitrumScript"
ScreenGui.Parent = game.CoreGui

local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 350, 0, 400)
MainFrame.Position = UDim2.new(0.5, -175, 0.5, -200)
MainFrame.BackgroundColor3 = Color3.new(0.05, 0.05, 0.05)
MainFrame.BackgroundTransparency = 0.1
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Parent = ScreenGui

local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0, 8)
UICorner.Parent = MainFrame

local TitleBar = Instance.new("Frame")
TitleBar.Name = "TitleBar"
TitleBar.Size = UDim2.new(1, 0, 0, 30)
TitleBar.Position = UDim2.new(0, 0, 0, 0)
TitleBar.BackgroundColor3 = Color3.new(0.1, 0.1, 0.1)
TitleBar.BorderSizePixel = 0
TitleBar.Parent = MainFrame

local UICorner2 = Instance.new("UICorner")
UICorner2.CornerRadius = UDim.new(0, 8)
UICorner2.Parent = TitleBar

local Title = Instance.new("TextLabel")
Title.Name = "Title"
Title.Size = UDim2.new(1, -80, 1, 0)
Title.Position = UDim2.new(0, 10, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "维特鲁姆脚本"
Title.TextColor3 = Color3.new(1, 1, 1)
Title.TextSize = 16
Title.Font = Enum.Font.GothamBold
Title.Parent = TitleBar

local CloseButton = Instance.new("TextButton")
CloseButton.Name = "CloseButton"
CloseButton.Size = UDim2.new(0, 25, 0, 25)
CloseButton.Position = UDim2.new(1, -30, 0.5, -12)
CloseButton.BackgroundColor3 = Color3.new(1, 0.2, 0.2)
CloseButton.BorderSizePixel = 0
CloseButton.Text = "×"
CloseButton.TextColor3 = Color3.new(1, 1, 1)
CloseButton.TextSize = 16
CloseButton.Font = Enum.Font.GothamBold
CloseButton.Parent = TitleBar

local UICorner3 = Instance.new("UICorner")
UICorner3.CornerRadius = UDim.new(0, 6)
UICorner3.Parent = CloseButton

local MinimizeButton = Instance.new("TextButton")
MinimizeButton.Name = "MinimizeButton"
MinimizeButton.Size = UDim2.new(0, 25, 0, 25)
MinimizeButton.Position = UDim2.new(1, -60, 0.5, -12)
MinimizeButton.BackgroundColor3 = Color3.new(0.2, 0.6, 1)
MinimizeButton.BorderSizePixel = 0
MinimizeButton.Text = "−"
MinimizeButton.TextColor3 = Color3.new(1, 1, 1)
MinimizeButton.TextSize = 16
MinimizeButton.Font = Enum.Font.GothamBold
MinimizeButton.Parent = TitleBar

local UICorner4 = Instance.new("UICorner")
UICorner4.CornerRadius = UDim.new(0, 6)
UICorner4.Parent = MinimizeButton

local CategoriesFrame = Instance.new("ScrollingFrame")
CategoriesFrame.Name = "CategoriesFrame"
CategoriesFrame.Size = UDim2.new(0, 120, 1, -30)
CategoriesFrame.Position = UDim2.new(0, 0, 0, 30)
CategoriesFrame.BackgroundColor3 = Color3.new(0.08, 0.08, 0.08)
CategoriesFrame.BorderSizePixel = 0
CategoriesFrame.ScrollBarThickness = 4
CategoriesFrame.ScrollBarImageColor3 = Color3.new(0.3, 0.3, 0.3)
CategoriesFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
CategoriesFrame.Parent = MainFrame

local ContentFrame = Instance.new("ScrollingFrame")
ContentFrame.Name = "ContentFrame"
ContentFrame.Size = UDim2.new(1, -120, 1, -30)
ContentFrame.Position = UDim2.new(0, 120, 0, 30)
ContentFrame.BackgroundColor3 = Color3.new(0.12, 0.12, 0.12)
ContentFrame.BorderSizePixel = 0
ContentFrame.ScrollBarThickness = 4
ContentFrame.ScrollBarImageColor3 = Color3.new(0.3, 0.3, 0.3)
ContentFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
ContentFrame.Parent = MainFrame

local UICorner5 = Instance.new("UICorner")
UICorner5.CornerRadius = UDim.new(0, 6)
UICorner5.Parent = ContentFrame

local MinimizedFrame = Instance.new("Frame")
MinimizedFrame.Name = "MinimizedFrame"
MinimizedFrame.Size = UDim2.new(0, 50, 0, 50)
MinimizedFrame.Position = UDim2.new(0.5, -25, 0, 10)
MinimizedFrame.BackgroundColor3 = Color3.new(0.05, 0.05, 0.05)
MinimizedFrame.BackgroundTransparency = 0.1
MinimizedFrame.BorderSizePixel = 0
MinimizedFrame.Active = true
MinimizedFrame.Draggable = true
MinimizedFrame.Visible = false
MinimizedFrame.Parent = ScreenGui

local UICorner6 = Instance.new("UICorner")
UICorner6.CornerRadius = UDim.new(0, 8)
UICorner6.Parent = MinimizedFrame

local MinimizedButton = Instance.new("TextButton")
MinimizedButton.Name = "MinimizedButton"
MinimizedButton.Size = UDim2.new(1, 0, 1, 0)
MinimizedButton.BackgroundTransparency = 1
MinimizedButton.Text = "维特鲁姆\n脚本"
MinimizedButton.TextColor3 = Color3.new(1, 1, 1)
MinimizedButton.TextSize = 10
MinimizedButton.Font = Enum.Font.Gotham
MinimizedButton.TextWrapped = true
MinimizedButton.Parent = MinimizedFrame

local categories = {"通用", "FPS游戏", "个人信息", "时间", "FE", "Doors", "自然灾害", "后门", "更新介绍", "作者的话"}
local currentCategory = "通用"

local categoryButtons = {}
local buttonAnimations = {}

local function createPulseAnimation(button)
    local pulse = Instance.new("UIGradient")
    pulse.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.new(0.3, 0.5, 1)),
        ColorSequenceKeypoint.new(0.5, Color3.new(0.5, 0.7, 1)),
        ColorSequenceKeypoint.new(1, Color3.new(0.3, 0.5, 1))
    })
    pulse.Rotation = 90
    pulse.Parent = button
    
    local tweenInfo = TweenInfo.new(2, Enum.EasingStyle.Linear, Enum.EasingDirection.InOut, -1)
    local tween = TweenService:Create(pulse, tweenInfo, {Rotation = 450})
    tween:Play()
    buttonAnimations[button] = tween
end

local function clearContent()
    for i, child in ipairs(ContentFrame:GetChildren()) do
        if child:IsA("GuiObject") then
            child:Destroy()
        end
    end
end

local function createCategoryButton(name, position)
    local button = Instance.new("TextButton")
    button.Name = name
    button.Size = UDim2.new(1, -10, 0, 35)
    button.Position = UDim2.new(0, 5, 0, position * 40 + 5)
    button.BackgroundColor3 = Color3.new(0.15, 0.15, 0.15)
    button.BorderSizePixel = 0
    button.Text = name
    button.TextColor3 = Color3.new(1, 1, 1)
    button.TextSize = 12
    button.Font = Enum.Font.Gotham
    button.TextWrapped = true
    button.Parent = CategoriesFrame
    
    local buttonCorner = Instance.new("UICorner")
    buttonCorner.CornerRadius = UDim.new(0, 6)
    buttonCorner.Parent = button
    
    categoryButtons[name] = button
    
    button.MouseEnter:Connect(function()
        if currentCategory ~= name then
            TweenService:Create(button, TweenInfo.new(0.2), {BackgroundColor3 = Color3.new(0.25, 0.25, 0.25)}):Play()
        end
    end)
    
    button.MouseLeave:Connect(function()
        if currentCategory ~= name then
            TweenService:Create(button, TweenInfo.new(0.2), {BackgroundColor3 = Color3.new(0.15, 0.15, 0.15)}):Play()
        end
    end)
    
    button.MouseButton1Click:Connect(function()
        currentCategory = name
        for btnName, btn in pairs(categoryButtons) do
            if btnName == name then
                TweenService:Create(btn, TweenInfo.new(0.3), {BackgroundColor3 = Color3.new(0.2, 0.4, 0.8)}):Play()
                createPulseAnimation(btn)
            else
                if buttonAnimations[btn] then
                    buttonAnimations[btn]:Cancel()
                    btn.BackgroundColor3 = Color3.new(0.15, 0.15, 0.15)
                    local gradient = btn:FindFirstChildOfClass("UIGradient")
                    if gradient then
                        gradient:Destroy()
                    end
                end
            end
        end
        clearContent()
        
        if currentCategory == "通用" then
            local function addButton(text, yPosition, script)
                local btn = Instance.new("TextButton")
                btn.Size = UDim2.new(1, -20, 0, 30)
                btn.Position = UDim2.new(0, 10, 0, yPosition)
                btn.BackgroundColor3 = Color3.new(0.2, 0.2, 0.2)
                btn.BorderSizePixel = 0
                btn.Text = text
                btn.TextColor3 = Color3.new(1, 1, 1)
                btn.TextSize = 12
                btn.Font = Enum.Font.Gotham
                btn.TextWrapped = true
                btn.Parent = ContentFrame
                
                local btnCorner = Instance.new("UICorner")
                btnCorner.CornerRadius = UDim.new(0, 4)
                btnCorner.Parent = btn
                
                btn.MouseEnter:Connect(function()
                    TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.new(0.3, 0.3, 0.3)}):Play()
                end)
                
                btn.MouseLeave:Connect(function()
                    TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.new(0.2, 0.2, 0.2)}):Play()
                end)
                
                if script then
                    btn.MouseButton1Click:Connect(function()
                        TweenService:Create(btn, TweenInfo.new(0.1), {BackgroundColor3 = Color3.new(0.4, 0.4, 0.4)}):Play()
                        wait(0.1)
                        TweenService:Create(btn, TweenInfo.new(0.1), {BackgroundColor3 = Color3.new(0.2, 0.2, 0.2)}):Play()
                        loadstring(script)()
                    end)
                end
            end
            
            addButton("飞行功能", 10, [[loadstring(game:HttpGet("https://raw.githubusercontent.com/mciklw/mciklwscript/refs/heads/main/flyvthree"))()]])
            addButton("飞车功能", 45, [[loadstring(game:HttpGet("https://raw.githubusercontent.com/mciklw/mciklwscript/refs/heads/main/vflyscript"))()]])
            addButton("无敌少侠飞行R15", 80, [[loadstring(game:HttpGet("https://raw.githubusercontent.com/H20CalibreYT/SystemBroken/main/script"))()]])
            addButton("无敌少侠飞行R6", 115, [[loadstring(game:HttpGet("https://raw.githubusercontent.com/ke9460394-dot/ugik/refs/heads/main/%E6%97%A0%E6%95%8C%E5%B0%91%E4%BE%A0%E9%A3%9E%E8%A1%8Cr6.txt"))()]])
            addButton("假延迟", 150, [[loadstring(game:HttpGet("https://pastebin.com/raw/GBmWn4eZ", true))()]])
            
            local speedFrame = Instance.new("Frame")
            speedFrame.Size = UDim2.new(1, -20, 0, 30)
            speedFrame.Position = UDim2.new(0, 10, 0, 185)
            speedFrame.BackgroundColor3 = Color3.new(0.2, 0.2, 0.2)
            speedFrame.BorderSizePixel = 0
            speedFrame.Parent = ContentFrame
            
            local speedCorner = Instance.new("UICorner")
            speedCorner.CornerRadius = UDim.new(0, 4)
            speedCorner.Parent = speedFrame
            
            local speedBox = Instance.new("TextBox")
            speedBox.Size = UDim2.new(0.6, 0, 1, 0)
            speedBox.Position = UDim2.new(0, 5, 0, 0)
            speedBox.BackgroundColor3 = Color3.new(0.3, 0.3, 0.3)
            speedBox.BorderSizePixel = 0
            speedBox.Text = "输入速度"
            speedBox.TextColor3 = Color3.new(1, 1, 1)
            speedBox.TextSize = 12
            speedBox.Font = Enum.Font.Gotham
            speedBox.Parent = speedFrame
            
            local boxCorner = Instance.new("UICorner")
            boxCorner.CornerRadius = UDim.new(0, 3)
            boxCorner.Parent = speedBox
            
            local applyButton = Instance.new("TextButton")
            applyButton.Size = UDim2.new(0.35, 0, 1, 0)
            applyButton.Position = UDim2.new(0.65, 0, 0, 0)
            applyButton.BackgroundColor3 = Color3.new(0.1, 0.5, 0.1)
            applyButton.BorderSizePixel = 0
            applyButton.Text = "应用速度"
            applyButton.TextColor3 = Color3.new(1, 1, 1)
            applyButton.TextSize = 12
            applyButton.Font = Enum.Font.Gotham
            applyButton.Parent = speedFrame
            
            local applyCorner = Instance.new("UICorner")
            applyCorner.CornerRadius = UDim.new(0, 3)
            applyCorner.Parent = applyButton
            
            applyButton.MouseButton1Click:Connect(function()
                local speed = tonumber(speedBox.Text)
                if speed and Player.Character and Player.Character:FindFirstChild("Humanoid") then
                    Player.Character.Humanoid.WalkSpeed = speed
                end
            end)
            
            addButton("AFK脚本", 220, [[wait(0.5)local ba=Instance.new("ScreenGui") local ca=Instance.new("TextLabel")local da=Instance.new("Frame") local _b=Instance.new("TextLabel")local ab=Instance.new("TextLabel")ba.Parent=game.CoreGui ba.ZIndexBehavior=Enum.ZIndexBehavior.Sibling;ca.Parent=ba;ca.Active=true ca.BackgroundColor3=Color3.new(0.176471,0.176471,0.176471)ca.Draggable=true ca.Position=UDim2.new(0.698610067,0,0.098096624,0)ca.Size=UDim2.new(0,304,0,52) ca.Font=Enum.Font.SourceSansSemibold;ca.Text="Anti Afk Kick Script"ca.TextColor3=Color3.new(0,1,1) ca.TextSize=22;da.Parent=ca da.BackgroundColor3=Color3.new(0.196078,0.196078,0.196078)da.Position=UDim2.new(0,0,1.0192306,0) da.Size=UDim2.new(0,304,0,107)_b.Parent=da _b.BackgroundColor3=Color3.new(0.176471,0.176471,0.176471)_b.Position=UDim2.new(0,0,0.800455689,0) _b.Size=UDim2.new(0,304,0,21)_b.Font=Enum.Font.Arial;_b.Text="Made by Warn" _b.TextColor3=Color3.new(1,1,1)_b.TextSize=20;ab.Parent=da ab.BackgroundColor3=Color3.new(0.176471,0.176471,0.176471)ab.Position=UDim2.new(0,0,0.158377379,0) ab.Size=UDim2.new(0,304,0,44)ab.Font=Enum.Font.ArialBold;ab.Text="Status: Script Started" ab.TextColor3=Color3.new(1,1,1)ab.TextSize=20;local bb=game:service'VirtualUser' game:service'Players'.LocalPlayer.Idled:connect(function() bb:CaptureController()bb:ClickButton2(Vector2.new()) ab.Text="You went idle and ROBLOX tried to kick you but we reflected it!"wait(2)ab.Text="Status: Script Started" end)]])
            addButton("死铁轨", 255, [[loadstring(game:HttpGet("https://raw.githubusercontent.com/gumanba/Scripts/refs/heads/main/DeadRails", true))()]])
            
            ContentFrame.CanvasSize = UDim2.new(0, 0, 0, 290)
            
        elseif currentCategory == "FPS游戏" then
            local btn = Instance.new("TextButton")
            btn.Size = UDim2.new(1, -20, 0, 30)
            btn.Position = UDim2.new(0, 10, 0, 10)
            btn.BackgroundColor3 = Color3.new(0.2, 0.2, 0.2)
            btn.BorderSizePixel = 0
            btn.Text = "透视和自瞄"
            btn.TextColor3 = Color3.new(1, 1, 1)
            btn.TextSize = 12
            btn.Font = Enum.Font.Gotham
            btn.Parent = ContentFrame
            
            local btnCorner = Instance.new("UICorner")
            btnCorner.CornerRadius = UDim.new(0, 4)
            btnCorner.Parent = btn
            
            btn.MouseButton1Click:Connect(function()
                loadstring(game:HttpGet("https://raw.githubusercontent.com/mciklw/mciklwscript/refs/heads/main/espaimbot"))()
            end)
            
            ContentFrame.CanvasSize = UDim2.new(0, 0, 0, 50)
            
        elseif currentCategory == "个人信息" then
            local infoLabel = Instance.new("TextLabel")
            infoLabel.Size = UDim2.new(1, -20, 0, 60)
            infoLabel.Position = UDim2.new(0, 10, 0, 10)
            infoLabel.BackgroundTransparency = 1
            infoLabel.Text = "用户名: " .. Player.Name .. "\n服务器: " .. game.JobId
            infoLabel.TextColor3 = Color3.new(1, 1, 1)
            infoLabel.TextSize = 12
            infoLabel.Font = Enum.Font.Gotham
            infoLabel.TextWrapped = true
            infoLabel.Parent = ContentFrame
            ContentFrame.CanvasSize = UDim2.new(0, 0, 0, 80)
            
        elseif currentCategory == "时间" then
            local timeLabel = Instance.new("TextLabel")
            timeLabel.Size = UDim2.new(1, -20, 0, 50)
            timeLabel.Position = UDim2.new(0, 10, 0, 10)
            timeLabel.BackgroundTransparency = 1
            timeLabel.Text = "加载中..."
            timeLabel.TextColor3 = Color3.new(1, 1, 1)
            timeLabel.TextSize = 14
            timeLabel.Font = Enum.Font.GothamBold
            timeLabel.TextWrapped = true
            timeLabel.Parent = ContentFrame
            
            local function updateTime()
                local time = os.date("*t")
                timeLabel.Text = string.format("北京时间: %04d年%02d月%02d日\n%02d:%02d:%02d", 
                    time.year, time.month, time.day, time.hour, time.min, time.sec)
            end
            
            updateTime()
            game:GetService("RunService").Heartbeat:Connect(updateTime)
            ContentFrame.CanvasSize = UDim2.new(0, 0, 0, 70)
            
        elseif currentCategory == "FE" then
            local function addButton(text, yPosition, script)
                local btn = Instance.new("TextButton")
                btn.Size = UDim2.new(1, -20, 0, 30)
                btn.Position = UDim2.new(0, 10, 0, yPosition)
                btn.BackgroundColor3 = Color3.new(0.2, 0.2, 0.2)
                btn.BorderSizePixel = 0
                btn.Text = text
                btn.TextColor3 = Color3.new(1, 1, 1)
                btn.TextSize = 12
                btn.Font = Enum.Font.Gotham
                btn.TextWrapped = true
                btn.Parent = ContentFrame
                
                local btnCorner = Instance.new("UICorner")
                btnCorner.CornerRadius = UDim.new(0, 4)
                btnCorner.Parent = btn
                
                if script then
                    btn.MouseButton1Click:Connect(function()
                        loadstring(script)()
                    end)
                end
            end
            
            addButton("拥抱", 10, [[loadstring(game:HttpGet("https://raw.githubusercontent.com/ExploitFin/Animations/refs/heads/main/Front%20and%20Back%20Hug%20Tool"))()]])
            addButton("R15动作（可见）", 45, [[loadstring(game:HttpGet("https://raw.githubusercontent.com/Boxten-Keyes/music/refs/heads/main/music%23%5Bscripts%5D/music%23%5Bmiscellaneous%5D/music%23%5Bfe%20r15%20animation%20player%5D.lua"))()]])
            addButton("变车", 80, [[loadstring(game:HttpGet("https://rawscripts.net/raw/Universal-Script-FE-SILLY-CAR-V1-48227"))()]])
            
            ContentFrame.CanvasSize = UDim2.new(0, 0, 0, 115)
            
        elseif currentCategory == "Doors" then
            local btn = Instance.new("TextButton")
            btn.Size = UDim2.new(1, -20, 0, 30)
            btn.Position = UDim2.new(0, 10, 0, 10)
            btn.BackgroundColor3 = Color3.new(0.2, 0.2, 0.2)
            btn.BorderSizePixel = 0
            btn.Text = "Doors汉化脚本"
            btn.TextColor3 = Color3.new(1, 1, 1)
            btn.TextSize = 12
            btn.Font = Enum.Font.Gotham
            btn.Parent = ContentFrame
            
            local btnCorner = Instance.new("UICorner")
            btnCorner.CornerRadius = UDim.new(0, 4)
            btnCorner.Parent = btn
            
            btn.MouseButton1Click:Connect(function()
                loadstring(game:HttpGet("\104\116\116\112\115\58\47\47\112\97\115\116\101\98\105\110\46\99\111\109\47\114\97\119\47\54\53\84\119\84\56\106\97"))()
            end)
            
            ContentFrame.CanvasSize = UDim2.new(0, 0, 0, 50)
            
        elseif currentCategory == "自然灾害" then
            local function addButton(text, yPosition, script)
                local btn = Instance.new("TextButton")
                btn.Size = UDim2.new(1, -20, 0, 30)
                btn.Position = UDim2.new(0, 10, 0, yPosition)
                btn.BackgroundColor3 = Color3.new(0.2, 0.2, 0.2)
                btn.BorderSizePixel = 0
                btn.Text = text
                btn.TextColor3 = Color3.new(1, 1, 1)
                btn.TextSize = 12
                btn.Font = Enum.Font.Gotham
                btn.Parent = ContentFrame
                
                local btnCorner = Instance.new("UICorner")
                btnCorner.CornerRadius = UDim.new(0, 4)
                btnCorner.Parent = btn
                
                if script then
                    btn.MouseButton1Click:Connect(function()
                        loadstring(script)()
                    end)
                end
            end
            
            addButton("黑洞", 10, [[loadstring(game:HttpGet("https://rawscripts.net/raw/Universal-Script-BLACK-HOLE-30646"))()]])
            addButton("反重力", 45, [[loadstring(game:HttpGet("https://pastebin.com/raw/96XzjEiK"))()]])
            
            ContentFrame.CanvasSize = UDim2.new(0, 0, 0, 80)
            
        elseif currentCategory == "后门" then
            local btn = Instance.new("TextButton")
            btn.Size = UDim2.new(1, -20, 0, 30)
            btn.Position = UDim2.new(0, 10, 0, 10)
            btn.BackgroundColor3 = Color3.new(0.2, 0.2, 0.2)
            btn.BorderSizePixel = 0
            btn.Text = "后门汉化"
            btn.TextColor3 = Color3.new(1, 1, 1)
            btn.TextSize = 12
            btn.Font = Enum.Font.Gotham
            btn.Parent = ContentFrame
            
            local btnCorner = Instance.new("UICorner")
            btnCorner.CornerRadius = UDim.new(0, 4)
            btnCorner.Parent = btn
            
            btn.MouseButton1Click:Connect(function()
                loadstring(game:HttpGet("https://raw.githubusercontent.com/pijiaobenMSJMleng/backdoor/refs/heads/main/backdoor.lua"))()
            end)
            
            ContentFrame.CanvasSize = UDim2.new(0, 0, 0, 50)
            
        elseif currentCategory == "更新介绍" then
            local updateLabel = Instance.new("TextLabel")
            updateLabel.Size = UDim2.new(1, -20, 0, 120)
            updateLabel.Position = UDim2.new(0, 10, 0, 10)
            updateLabel.BackgroundTransparency = 1
            updateLabel.Text = "2025-10-3更新介绍\n\n1：UI更新\n2：增加FE，Doors，自然灾害，后门，更新介绍分类"
            updateLabel.TextColor3 = Color3.new(1, 1, 1)
            updateLabel.TextSize = 12
            updateLabel.Font = Enum.Font.Gotham
            updateLabel.TextWrapped = true
            updateLabel.TextXAlignment = Enum.TextXAlignment.Left
            updateLabel.TextYAlignment = Enum.TextYAlignment.Top
            updateLabel.Parent = ContentFrame
            ContentFrame.CanvasSize = UDim2.new(0, 0, 0, 140)
            
        elseif currentCategory == "作者的话" then
            local messageLabel = Instance.new("TextLabel")
            messageLabel.Size = UDim2.new(1, -20, 0, 80)
            messageLabel.Position = UDim2.new(0, 10, 0, 10)
            messageLabel.BackgroundTransparency = 1
            messageLabel.Text = "此脚本为缝合脚本感谢你的使用\n\nQQ：3937646033\n\nQQ群：873920318"
            messageLabel.TextColor3 = Color3.new(1, 1, 1)
            messageLabel.TextSize = 12
            messageLabel.Font = Enum.Font.Gotham
            messageLabel.TextWrapped = true
            messageLabel.Parent = ContentFrame
            ContentFrame.CanvasSize = UDim2.new(0, 0, 0, 100)
        end
    end)
end

for i, category in ipairs(categories) do
    createCategoryButton(category, i-1)
end

CategoriesFrame.CanvasSize = UDim2.new(0, 0, 0, #categories * 40 + 10)

categoryButtons["通用"].BackgroundColor3 = Color3.new(0.2, 0.4, 0.8)
createPulseAnimation(categoryButtons["通用"])

CloseButton.MouseButton1Click:Connect(function()
    TweenService:Create(MainFrame, TweenInfo.new(0.3), {Size = UDim2.new(0, 0, 0, 0)}):Play()
    wait(0.3)
    ScreenGui:Destroy()
end)

MinimizeButton.MouseButton1Click:Connect(function()
    TweenService:Create(MainFrame, TweenInfo.new(0.3), {Size = UDim2.new(0, 0, 0, 0)}):Play()
    wait(0.3)
    MainFrame.Visible = false
    MinimizedFrame.Visible = true
end)

MinimizedButton.MouseButton1Click:Connect(function()
    MinimizedFrame.Visible = false
    MainFrame.Visible = true
    MainFrame.Size = UDim2.new(0, 0, 0, 0)
    TweenService:Create(MainFrame, TweenInfo.new(0.3), {Size = UDim2.new(0, 350, 0, 400)}):Play()
end)

clearContent()
local welcomeLabel = Instance.new("TextLabel")
welcomeLabel.Size = UDim2.new(1, -20, 0, 40)
welcomeLabel.Position = UDim2.new(0, 10, 0, 10)
welcomeLabel.BackgroundTransparency = 1
welcomeLabel.Text = "请选择左侧分类"
welcomeLabel.TextColor3 = Color3.new(1, 1, 1)
welcomeLabel.TextSize = 14
welcomeLabel.Font = Enum.Font.GothamBold
welcomeLabel.Parent = ContentFrame
ContentFrame.CanvasSize = UDim2.new(0, 0, 0, 60)

local backgroundAnimation = Instance.new("UIGradient")
backgroundAnimation.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.new(0.3, 0.3, 0.5)),
    ColorSequenceKeypoint.new(0.5, Color3.new(0.4, 0.4, 0.6)),
    ColorSequenceKeypoint.new(1, Color3.new(0.3, 0.3, 0.5))
})
backgroundAnimation.Rotation = 45
backgroundAnimation.Parent = MainFrame

local bgTween = TweenService:Create(backgroundAnimation, TweenInfo.new(3, Enum.EasingStyle.Linear, Enum.EasingDirection.InOut, -1), {Rotation = 405})
bgTween:Play()
