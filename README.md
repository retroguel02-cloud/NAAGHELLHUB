local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "Naag's HeLL Hub",
   Icon = 0, 
   LoadingTitle = "BYPASSANDO BDS",
   LoadingSubtitle = "Por Mr_Retro",
   ShowText = "Naag's Hell Hub", 
   Theme = "Default",

   ToggleUIKeybind = "K", -- The keybind to toggle the UI visibility (string like "K" or Enum.KeyCode)

   DisableRayfieldPrompts = false,
   DisableBuildWarnings = false, -- Prevents Rayfield from emitting warnings when the script has a version mismatch with the interface.

   -- ScriptID = "sid_xxxxxxxxxxxx", -- Your Script ID from developer.sirius.menu — enables analytics, managed keys, and script hosting

   ConfigurationSaving = {
      Enabled = true,
      FolderName = nil, -- Create a custom folder for your hub/game
      FileName = "nAAG"
   },

   Discord = {
      Enabled = false, -- Prompt the user to join your Discord server if their executor supports it
      Invite = "noinvitelink", -- The Discord invite code, do not include Discord.gg/. E.g. Discord.gg/ABCD would be ABCD
      RememberJoins = true -- Set this to false to make them join the Discord every time they load it up
   },

   KeySystem = false, -- Set this to true to use our key system
   KeySettings = {
      Title = "Untitled",
      Subtitle = "Key System",
      Note = "No method of obtaining the key is provided", -- Use this to tell the user how to get a key
      FileName = "Key", -- It is recommended to use something unique, as other scripts using Rayfield may overwrite your key file
      SaveKey = true, -- The user's key will be saved, but if you change the key, they will be unable to use your script
      GrabKeyFromSite = false, -- If this is true, set Key below to the RAW site you would like Rayfield to get the key from
      Key = {"Hello"} -- List of keys that the system will accept, can be RAW file links (pastebin, github, etc.) or simple strings ("hello", "key22")
   }
})

local BypassTab = Window:CreateTab("ABILIDADES BYPASSADAS", 87753283520706) -- Title, Image
local PlayerTab = Window:CreateTab("OUTRAS COISAS", 87753283520706) -- Title, Image

local Button = BypassTab:CreateButton({
   Name = "ROCKER",
   Callback = function()
   game:GetService("ReplicatedStorage"):WaitForChild("PowerToggle"):FireServer()
   end,
})

local Button = BypassTab:CreateButton({
   Name = "ARROMBADO [NEW]",
   Callback = function()
   game:GetService("ReplicatedStorage"):WaitForChild("ExplosionEvent"):FireServer()
   end,
})

local Button = BypassTab:CreateButton({
   Name = "BLOXY COLA [VELOCIDADE]",
   Callback = function()
   game:GetService("ReplicatedStorage"):WaitForChild("DoritosPowerUpEvents"):WaitForChild("ActivatePowerUp"):FireServer()
   end,
})

local Button = BypassTab:CreateButton({
   Name = "Hollow Purple [Presisa Dela]",
   Callback = function()
   game:GetService("Players").LocalPlayer.Character:WaitForChild("Hollow Purple"):WaitForChild("RemoteEvent"):FireServer()
   end,
})

local Button = BypassTab:CreateButton({
   Name = "AK47 [OP]",
   Callback = function()
   game:GetService("ReplicatedStorage"):WaitForChild("ShootEvent"):FireServer()
   end,
})

local Button = BypassTab:CreateButton({
   Name = "INVISIVEL",
   Callback = function()
       local args = {
           game:GetService("Players").LocalPlayer, -- A vírgula vai aqui!
           true
       }
       
       -- Verifica se o evento existe antes de disparar pra não dar erro no console
       local event = game:GetService("ReplicatedStorage"):FindFirstChild("InvisibilityEvent")
       if event then
           event:FireServer(unpack(args))
       else
           print("Vish mn, o evento InvisibilityEvent n foi encontrado :(")
       end
   end,
})

local Toggle = PlayerTab:CreateToggle({
   Name = "ANTI VOID",
   CurrentValue = false,
   Flag = "TogglePlataforma", 
   Callback = function(Value)
       _G.PlatformEnabled = Value -- Usamos uma variável global pra controlar o loop
       
       while _G.PlatformEnabled do
           local char = game.Players.LocalPlayer.Character
           if char and char:FindFirstChild("HumanoidRootPart") then
               -- Cria a part quadrada
               local part = Instance.new("Part")
               part.Size = Vector3.new(5, 1, 5) -- Tamanho do quadrado
               part.Position = char.HumanoidRootPart.Position + Vector3.new(0, -3.5, 0) -- Debaixo do player
               part.Anchored = true
               part.BrickColor = BrickColor.Random() -- Cores coloridas/aleatórias
               part.Parent = game.Workspace
               
               -- Deleta a part depois de 2 segundos pro mapa não travar
               game:GetService("Debris"):AddItem(part, 2)
           end
           task.wait(0.1) -- Ajusta a velocidade de criação
       end
   end,
})

local Toggle = PlayerTab:CreateToggle({
   Name = "Fling (Girar Rápido)",
   CurrentValue = false,
   Flag = "FlingToggle",
   Callback = function(Value)
       local char = game.Players.LocalPlayer.Character
       if not char then return end
       local root = char:FindFirstChild("HumanoidRootPart")
       if not root then return end

       if Value then
           -- Cria a força de rotação
           local gyro = Instance.new("BodyAngularVelocity")
           gyro.Name = "FlingForce"
           gyro.Parent = root
           gyro.MaxTorque = Vector3.new(0, math.huge, 0) -- Força máxima no eixo Y
           gyro.AngularVelocity = Vector3.new(0, 100, 0) -- VELOCIDADE EXTREMA!
       else
           -- Remove a força quando desligar
           if root:FindFirstChild("FlingForce") then
               root.FlingForce:Destroy()
           end
       end
   end,
})

local Toggle = PlayerTab:CreateToggle({
   Name = "Shoot Spam (ULTRA FAST)",
   CurrentValue = false,
   Flag = "SpamShoot1", 
   Callback = function(Value)
       _G.SpamShoot = Value -- Define se o spam tá ligado ou desligado
       
       if Value then
           -- Inicia uma "thread" separada pra não travar sua GUI
           task.spawn(function()
               local shootEvent = game:GetService("ReplicatedStorage"):WaitForChild("ShootEvent")
               
               while _G.SpamShoot do
                   shootEvent:FireServer()
                   task.wait() -- Isso aqui faz o disparo ser na velocidade máxima do motor do jogo!
               end
           end)
       end
   end,
})
