local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/xHeptc/Kavo-UI-Library/main/source.lua"))()

local Window = Library.CreateLib("เสือก", "DarkTheme")

local Tab = Window:NewTab("ฟาร์ม")

local Section = Tab:NewSection("auto farm")

Section:NewToggle("auto farm", "ToggleInfo", function(state)
    if state then
        print("Toggle On")
 _G.loop = true
while _G.loop do wait()
game:GetService("ReplicatedStorage"):WaitForChild("Packages"):WaitForChild("_Index"):WaitForChild("sleitnick_knit@1.5.1"):WaitForChild("knit"):WaitForChild("Services"):WaitForChild("TrainService"):WaitForChild("RE"):WaitForChild("Train"):FireServer()
end
    else
        print("Toggle Off")
         _G.loop = false
while _G.loop do wait()
game:GetService("ReplicatedStorage"):WaitForChild("Packages"):WaitForChild("_Index"):WaitForChild("sleitnick_knit@1.5.1"):WaitForChild("knit"):WaitForChild("Services"):WaitForChild("TrainService"):WaitForChild("RE"):WaitForChild("Train"):FireServer()
end
    end
end)

Section:NewToggle("Rebirth", "ToggleInfo", function(state)
    if state then
        print("Toggle On")
_G.loop = true
while true do wait()
    game:GetService("ReplicatedStorage"):WaitForChild("Packages"):WaitForChild("_Index"):WaitForChild("sleitnick_knit@1.5.1"):WaitForChild("knit"):WaitForChild("Services"):WaitForChild("RebirthService"):WaitForChild("RF"):WaitForChild("Rebirth"):InvokeServer()
    end
    else
        print("Toggle Off")
        _G.loop = flase
while true do wait()
    game:GetService("ReplicatedStorage"):WaitForChild("Packages"):WaitForChild("_Index"):WaitForChild("sleitnick_knit@1.5.1"):WaitForChild("knit"):WaitForChild("Services"):WaitForChild("RebirthService"):WaitForChild("RF"):WaitForChild("Rebirth"):InvokeServer()
    end
    end
end)

Section:NewToggle("auto spin", "ToggleInfo", function(state)
    if state then
        print("Toggle On")
_G.loop = true
while true do Wait()
        game:GetService("ReplicatedStorage"):WaitForChild("Packages"):WaitForChild("_Index"):WaitForChild("sleitnick_knit@1.5.1"):WaitForChild("knit"):WaitForChild("Services"):WaitForChild("SpinningWheelService"):WaitForChild("RF"):WaitForChild("StartSpin"):InvokeServer()
        end
    else
        print("Toggle Off")
_G.loop = flase
while true do Wait()
        game:GetService("ReplicatedStorage"):WaitForChild("Packages"):WaitForChild("_Index"):WaitForChild("sleitnick_knit@1.5.1"):WaitForChild("knit"):WaitForChild("Services"):WaitForChild("SpinningWheelService"):WaitForChild("RF"):WaitForChild("StartSpin"):InvokeServer()
        end
    end
end)

Section:NewToggle("Teleport to the best area", "ToggleInfo", function(state)
    if state then
        print("Toggle On")
_G.loop = true
while _G.loop do wait()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(-1205.55469, 806.610107, 932.413696, 0.999045968, 0, 0.043671146, 0, 1, 0, -0.043671146, 0, 0.999045968)
end
    else
        print("Toggle Off")
_G.loop = flase
while _G.loop do wait()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(-1205.55469, 806.610107, 932.413696, 0.999045968, 0, 0.043671146, 0, 1, 0, -0.043671146, 0, 0.999045968)
end
    end
end)
