# Ryplay67-
local Players = game:GetService("Players")
local DataStoreService = game:GetService("DataStoreService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local DataStore = DataStoreService:GetDataStore("PlayerData")

-- Criar evento de teleporte
local TeleportEvent = Instance.new("RemoteEvent")
TeleportEvent.Name = "TeleportEvent"
TeleportEvent.Parent = ReplicatedStorage

Players.PlayerAdded:Connect(function(player)

	-- Leaderstats
	local leaderstats = Instance.new("Folder")
	leaderstats.Name = "leaderstats"
	leaderstats.Parent = player

	local coins = Instance.new("IntValue")
	coins.Name = "Coins"
	coins.Parent = leaderstats

	local xp = Instance.new("IntValue")
	xp.Name = "XP"
	xp.Parent = leaderstats

	local level = Instance.new("IntValue")
	level.Name = "Level"
	level.Parent = leaderstats

	-- Carregar dados
	local data
	pcall(function()
		data = DataStore:GetAsync(player.UserId)
	end)

	if data then
		coins.Value = data.Coins
		xp.Value = data.XP
		level.Value = data.Level
	else
		coins.Value = 0
		xp.Value = 0
		level.Value = 1
	end

	-- Recompensa automática
	while player.Parent do
		task.wait(30)

		coins.Value += 10
		xp.Value += 5

		if xp.Value >= 100 then
			xp.Value = 0
			level.Value += 1
		end
	end
end)

-- Salvar dados
Players.PlayerRemoving:Connect(function(player)

	local data = {
		Coins = player.leaderstats.Coins.Value,
		XP = player.leaderstats.XP.Value,
		Level = player.leaderstats.Level.Value
	}

	pcall(function()
		DataStore:SetAsync(player.UserId, data)
	end)
end)

-- Sistema de teleporte
TeleportEvent.OnServerEvent:Connect(function(player, lugar)

	local character = player.Character
	if not character then return end

	local root = character:FindFirstChild("HumanoidRootPart")
	if not root then return end

	if lugar == "Spawn" and workspace:FindFirstChild("SpawnTP") then
		root.CFrame = workspace.SpawnTP.CFrame + Vector3.new(0,3,0)
	end

	if lugar == "Shop" and workspace:FindFirstChild("ShopTP") then
		root.CFrame = workspace.ShopTP.CFrame + Vector3.new(0,3,0)
	end

	if lugar == "Arena" and workspace:FindFirstChild("ArenaTP") then
		root.CFrame = workspace.ArenaTP.CFrame + Vector3.new(0,3,0)
	end

end)  
