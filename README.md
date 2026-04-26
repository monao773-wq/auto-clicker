-- [[ 限界突破設定 ]]
local TOGGLE_KEY = Enum.KeyCode.F5
local clickActive = false
local player = game:GetService("Players").LocalPlayer
local runService = game:GetService("RunService")

-- [[ キー監視 ]]
game:GetService("UserInputService").InputBegan:Connect(function(input, gpe)
    if gpe then return end
    if input.KeyCode == TOGGLE_KEY then
        clickActive = not clickActive
        print("SYSTEM LIMIT CLICK: " .. (clickActive and "ON" or "OFF"))
    end
end)

-- [[ 限界突破：レンダリング同期ループ ]]
-- 画面が更新されるたびに実行される最速のイベント
runService.RenderStepped:Connect(function()
    if clickActive then
        local char = player.Character
        local tool = char and char:FindFirstChildOfClass("Tool")
        
        -- 1描画フレーム内でさらに5回重複実行
        -- これ以上増やすとパケット詰まり（キック）のリスクが激増します
        for i = 1, 5 do
            if tool then
                tool:Activate()
            end
            if mouse1click then
                mouse1click()
            end
        end
    end
end)

print("--- 限界突破版ロード完了 (F5) ---")
