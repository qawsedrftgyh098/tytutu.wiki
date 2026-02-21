-- 基础服务定义
local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")
local TeleportService = game:GetService("TeleportService")
local HttpService = game:GetService("HttpService")
local StarterGui = game:GetService("StarterGui")
local VirtualUser = game:GetService("VirtualUser")

local LocalPlayer = Players.LocalPlayer
local CurrentCamera = Workspace.CurrentCamera

-- 加载 UI 库
local UI_Library_URL = "https://raw.githubusercontent.com/114514lzkill/ui/refs/heads/main/ui.lua"
local Library = loadstring(game:HttpGet(UI_Library_URL))()

-- 创建窗口
local Window = Library:CreateWindow({
    ["Folder"] = "MyTestHub",
    ["Title"] = "云天中心",  -- 修改为云天中心
    ["Author"] = "wind ui",
    ["Icon"] = "rbxassetid://7734068321",
    HideSearchBar = false,
})

-- 添加用户信息显示
local function ShowUserInfo()
    local playerName = LocalPlayer.Name
    local playerId = LocalPlayer.UserId
    local displayName = LocalPlayer.DisplayName
    
    -- 在控制台输出
    print(string.format("当前用户: %s (ID: %d) 显示名: %s", playerName, playerId, displayName))
    
    -- 发送游戏内通知
    StarterGui:SetCore("SendNotification", {
        Title = "欢迎使用云天中心",
        Text = string.format("玩家: %s | ID: %d", displayName, playerId),
        Duration = 5
    })
end

-- 调用显示函数
ShowUserInfo()

-------------------------------------------------------------------------
-- Tab: 公告 (Announcements)
-------------------------------------------------------------------------
local Tab_Notice = Window:Tab({
    ["Locked"] = false,
    ["Title"] = "公告",
    ["Icon"] = "rbxassetid://115466270141583",
})

Tab_Notice:Section({
    TextSize = 17,
    ["Title"] = "作者QQ1082457309，云天中心",  -- 修改为云天中心
    TextXAlignment = "Left",
})

-- 在公告标签页显示用户信息
Tab_Notice:Section({
    TextSize = 20,
    Title = "用户信息",
    TextXAlignment = "Center",
})

Tab_Notice:Label({
    Text = string.format("用户名: %s", LocalPlayer.Name),
    TextSize = 16,
    TextColor = Color3.new(0, 1, 0)
})

Tab_Notice:Label({
    Text = string.format("显示名: %s", LocalPlayer.DisplayName),
    TextSize = 16,
    TextColor = Color3.new(0, 1, 0)
})

Tab_Notice:Label({
    Text = string.format("用户ID: %d", LocalPlayer.UserId),
    TextSize = 16,
    TextColor = Color3.new(0, 1, 0)
})

-------------------------------------------------------------------------
-- Tab: 通用 (General)
-------------------------------------------------------------------------
local Tab_General = Window:Tab({
    ["Locked"] = false,
    ["Title"] = "通用",
    ["Icon"] = "rbxassetid://18520370419",
})

Tab_General:Button({
    ["Title"] = "反挂机",
    ["Desc"] = "反挂机踢出",
    ["Callback"] = function()
        print("Anti Afk On")
        LocalPlayer.Idled:Connect(function()
            VirtualUser:Button2Down(Vector2.new(0, 0), CurrentCamera.CFrame)
            wait(1)
            VirtualUser:Button2Up(Vector2.new(0, 0), CurrentCamera.CFrame)
        end)
        StarterGui:SetCore("SendNotification", {
            ["Title"] = "反挂机2已开启",
            ["Text"] = "虽然不知道有没有增强",
            ["Duration"] = 5,
        })
    end
})

Tab_General:Button({
    ["Title"] = "无敌少侠飞行脚本",
    ["Desc"] = "只支持R15",
    ["Callback"] = function()
        loadstring(game:HttpGet("https://rawscripts.net/raw/Universal-Script-Invinicible-Flight-R15-45414"))()
    end
})

Tab_General:Button({
    ["Title"] = "飞行",
    ["Desc"] = "普通飞行",
    ["Callback"] = function()
        loadstring(game:HttpGet("https://raw.githubusercontent.com/114514lzkill/-/refs/heads/main/%E9%A3%9E%E8%A1%8C%E8%84%9A%E6%9C%AC.lua"))()
    end
})

Tab_General:Button({
    ["Title"] = "开启玩家进出服务器提示",
    ["Desc"] = "......",
    ["Callback"] = function()
        loadstring(game:HttpGet("https://raw.githubusercontent.com/boyscp/scriscriptsc/main/bbn.lua"))()
    end
})

Tab_General:Slider({
    ["Title"] = "速度设置",
    ["Step"] = 1,
    ["Value"] = { Min = 16, Default = 16, Max = 1000 },
    ["Callback"] = function(Value)
        -- 注意：部分UI库传入的是table，如果是table取第一个值
        local speed = type(Value) == "table" and Value[1] or Value
        if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
            LocalPlayer.Character.Humanoid.WalkSpeed = speed
        end
    end
})

Tab_General:Slider({
    ["Title"] = "跳跃设置",
    ["Step"] = 1,
    ["Value"] = { Min = 50, Default = 50, Max = 200 },
    ["Callback"] = function(Value)
        local jump = type(Value) == "table" and Value[1] or Value
        if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
            LocalPlayer.Character.Humanoid.JumpPower = jump
        end
    end
})

Tab_General:Slider({
    ["Title"] = "头部大小",
    ["Step"] = 0.1,
    ["Value"] = { Min = 0.5, Default = 1, Max = 100 },
    ["Callback"] = function(Value)
        -- 原逻辑似乎不完整，这里根据标题还原逻辑
        local size = type(Value) == "table" and Value[1] or Value
        if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Head") then
            LocalPl