My current roblox code : 

game.Players.PlayerAdded:Connect(function(player)
	-- Create leaderstats folder
	local leaderstats = Instance.new("Folder")
	leaderstats.Name = "leaderstats"
	leaderstats.Parent = player

	-- Create Money stat
	local money = Instance.new("IntValue")
	money.Name = "Money"
	money.Value = 0
	money.Parent = leaderstats
end)
	

    local ReplicatedStorage = game:GetService("ReplicatedStorage")
local hitEvent = ReplicatedStorage:WaitForChild("TargetHit")

hitEvent.OnServerEvent:Connect(function(player)
	local leaderstats = player:FindFirstChild("leaderstats")
	if not leaderstats then return end

	local money = leaderstats:FindFirstChild("Money")
	if not money then return end

	money.Value += 5
end)


local Players = game:GetService("Players")

Players.PlayerAdded:Connect(function(player)
	local playerGui = player:WaitForChild("PlayerGui")

	task.wait(1) -- give Roblox a moment (important)

	local gui = Instance.new("ScreenGui")
	gui.Name = "WelcomeGui"
	gui.ResetOnSpawn = false

	local label = Instance.new("TextLabel")
	label.Size = UDim2.new(1, 0, 0, 60)
	label.Position = UDim2.new(0, 0, 0.1, 0)
	label.BackgroundTransparency = 1
	label.TextScaled = true
	label.Font = Enum.Font.GothamBold
	label.TextColor3 = Color3.fromRGB(255, 255, 255)
	label.Text = "Welcome to the game, " .. player.Name .. "!"

	label.Parent = gui
	gui.Parent = playerGui

	task.delay(5, function()
		gui:Destroy()
	end)
end)


local ReplicatedStorage = game:GetService("ReplicatedStorage")
local shootEvent = ReplicatedStorage:WaitForChild("ShootPlayer")

local DAMAGE = 17 -- ~6 shots to kill

shootEvent.OnServerEvent:Connect(function(player, hitPart)
	if not hitPart then return end

	local character = hitPart:FindFirstAncestorOfClass("Model")
	if not character then return end

	local humanoid = character:FindFirstChild("Humanoid")
	if not humanoid then return end

	-- prevent self damage
	if character == player.Character then return end

	humanoid:TakeDamage(DAMAGE)
end)



local tool = script.Parent
local player = game.Players.LocalPlayer
local mouse = player:GetMouse()
local Debris = game:GetService("Debris")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local shootEvent = ReplicatedStorage:WaitForChild("ShootPlayer")
local targetEvent = ReplicatedStorage:WaitForChild("TargetHit")

local BULLET_SPEED = 150

tool.Activated:Connect(function()
	local character = player.Character
	if not character then return end

	local handle = tool:FindFirstChild("Handle")
	if not handle then return end

	-- sound
	local shootSound = handle:FindFirstChild("ShootSound")
	if shootSound then
		shootSound:Stop()
		shootSound:Play()
	end

	-- bullet
	local bullet = Instance.new("Part")
	bullet.Size = Vector3.new(0.25, 0.25, 0.25)
	bullet.Shape = Enum.PartType.Ball
	bullet.Material = Enum.Material.Neon
	bullet.Color = Color3.fromRGB(255, 255, 0)
	bullet.CanCollide = false
	bullet.Anchored = false
	bullet.CFrame = CFrame.new(handle.Position, mouse.Hit.Position)
	bullet.Parent = workspace

	-- velocity
	local velocity = Instance.new("BodyVelocity")
	velocity.Velocity = bullet.CFrame.LookVector * BULLET_SPEED
	velocity.MaxForce = Vector3.new(1e5, 1e5, 1e5)
	velocity.Parent = bullet

	Debris:AddItem(bullet, 3)

	-- hit detection
	bullet.Touched:Connect(function(hit)
		if hit:IsDescendantOf(character) then return end

		-- PLAYER HIT
		if hit.Parent:FindFirstChild("Humanoid") then
			shootEvent:FireServer(hit)
			bullet:Destroy()
			return
		end

		-- TARGET HIT
		if hit.Name == "Target" then
			targetEvent:FireServer()

			game.StarterGui:SetCore("SendNotification", {
				Title = "Nice Shot!",
				Text = "+5 Money 💰",
				Duration = 2
			})

			bullet:Destroy()
			return
		end
	end)
end)
