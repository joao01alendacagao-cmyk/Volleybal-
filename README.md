local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "⭐️ KZIN HUB ⭐️",
   LoadingTitle = "Carregando Funções...",
   LoadingSubtitle = "by Kzin",
   ConfigurationSaving = {
      Enabled = false
   },
   KeySystem = false
})

-- Remote das Recompensas que você enviou
local remote = game:GetService("ReplicatedStorage"):WaitForChild("Packages"):WaitForChild("_Index"):WaitForChild("sleitnick_knit@1.7.0"):WaitForChild("knit"):WaitForChild("Services"):WaitForChild("SeasonService"):WaitForChild("RF"):WaitForChild("RequestRankedReward")

-- Criando a Aba Principal
local Tab = Window:CreateTab("Recompensas", 4483362458) 

-- Texto em VERMELHO para destacar
Tab:CreateLabel("SISTEMA DE AUTO-RESGATE", 4483362458, Color3.fromRGB(255, 0, 0))

-- 1. LUCKY SPIN
Tab:CreateToggle({
   Name = "Auto Lucky Spin",
   CurrentValue = false,
   Flag = "ToggleSpin", 
   Callback = function(Value)
      _G.AutoSpin = Value
      while _G.AutoSpin do
         pcall(function() remote:InvokeServer(1) end)
         task.wait(5)
      end
   end,
})

-- 2. YEN
Tab:CreateToggle({
   Name = "Auto Yen",
   CurrentValue = false,
   Flag = "ToggleYen",
   Callback = function(Value)
      _G.AutoYen = Value
      while _G.AutoYen do
         pcall(function() remote:InvokeServer(2) end)
         task.wait(5)
      end
   end,
})

-- 3. HABILIDADES
Tab:CreateToggle({
   Name = "Auto Habilidades",
   CurrentValue = false,
   Flag = "ToggleHabi",
   Callback = function(Value)
      _G.AutoHabi = Value
      while _G.AutoHabi do
         pcall(function() remote:InvokeServer(4) end)
         task.wait(5)
      end
   end,
})

-- Aviso
Rayfield:Notify({
   Title = "KZIN HUB",
   Content = "Clique no ícone de Estrela para ver as funções!",
   Duration = 6,
   Image = 4483362458,
})
