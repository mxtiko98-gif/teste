--// SERVICES
local player = game.Players.LocalPlayer
local rs = game:GetService("ReplicatedStorage")
 
--// OBJETOS
local remote = rs:WaitForChild("CodeEvent")
local display = workspace:WaitForChild("/") -- MUDA SE PRECISAR
 
--// FUNÇÃO PRIMEIRA SENHA (UserId)
local function primeiraSenha()
	local id = player.UserId % 100000000
	local senha = tostring(id)
 
	while #senha < 8 do
		senha = "0"..senha
	end
 
	return senha
end
 
--// FUNÇÃO PEGAR SEGUNDA SENHA
local function pegarSegunda()
	local senha = ""
 
	for i = 1,8 do
		local txt = display:WaitForChild("n"..i)
			:WaitForChild("SurfaceGui")
			:WaitForChild("TextLabel").Text
 
		senha = senha .. txt
	end
 
	return senha
end
 
--// EXECUÇÃO
task.spawn(function()
	-- 1ª senha
	local s1 = primeiraSenha()
	print("Primeira senha:", s1)
 
	remote:FireServer(s1)
 
	-- espera atualizar display
	task.wait(2)
 
	-- 2ª senha
	local s2 = pegarSegunda()
	print("Segunda senha:", s2)
 
	remote:FireServer(s2)
end)
