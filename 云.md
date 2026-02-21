-- 在创建窗口后添加用户信息显示
local function ShowUserInfo()
    -- 获取玩家名称和ID
    local playerName = LocalPlayer.Name
    local playerId = LocalPlayer.UserId
    local displayName = LocalPlayer.DisplayName
    
    -- 在控制台输出
    print(string.format("当前用户: %s (ID: %d) 显示名: %s", playerName, playerId, displayName))
    
    -- 发送游戏内通知
    StarterGui:SetCore("SendNotification", {
        Title = "欢迎使用开云脚本",
        Text = string.format("玩家: %s | ID: %d", displayName, playerId),
        Duration = 5
    })
    
    -- 如果有UI库支持显示文本，可以添加到公告栏
    if Tab_Notice then
        Tab_Notice:Label({
            Text = string.format("当前玩家: %s (ID: %d)", displayName, playerId),
            TextSize = 16,
            TextColor = Color3.new(1, 1, 0)
        })
    end
end

-- 调用显示函数
ShowUserInfo()
