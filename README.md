-- Inicializa o jogador e variáveis para controle de Aimbot e NoClip
local player = game.Players.LocalPlayer
local aimbotEnabled = false  -- Aimbot começa desligado
local noClipEnabled = false -- NoClip começa desligado

-- Função para alternar o estado do Aimbot
local function toggleAimbot()
    aimbotEnabled = not aimbotEnabled
    if aimbotEnabled then
        print("Aimbot Ativado!")
    else
        print("Aimbot Desativado!")
    end
end

-- Função para alternar o estado do NoClip
local function toggleNoClip()
    noClipEnabled = not noClipEnabled
    if noClipEnabled then
        print("NoClip Ativado!")
    else
        print("NoClip Desativado!")
    end
end

-- Função para ativar o Aimbot
local function enableAimbot()
    -- Usar o `RenderStepped` para garantir que o Aimbot funcione em tempo real
    game:GetService("RunService").RenderStepped:Connect(function()
        if aimbotEnabled then
            -- Encontrar o alvo mais próximo
            local closestTarget = nil
            local shortestDistance = math.huge

            -- Iterar por todos os jogadores para encontrar o alvo mais próximo
            for _, otherPlayer in ipairs(game.Players:GetPlayers()) do
                if otherPlayer ~= player and otherPlayer.Character and otherPlayer.Character:FindFirstChild("Head") then
                    local targetHead = otherPlayer.Character.Head
                    local distance = (targetHead.Position - player.Character.HumanoidRootPart.Position).magnitude
                    if distance < shortestDistance then
                        closestTarget = otherPlayer
                        shortestDistance = distance
                    end
                end
            end

            -- Se encontrou o alvo mais próximo, ajustar a câmera para mirar nele
            if closestTarget then
                local targetHead = closestTarget.Character.Head
                local camera = game.Workspace.CurrentCamera
                local direction = (targetHead.Position - camera.CFrame.Position).unit
                -- Ajustar a câmera para mirar no alvo
                camera.CFrame = CFrame.new(camera.CFrame.Position, targetHead.Position)
            end
        end
    end)
end

-- Função para desabilitar o Aimbot
local function disableAimbot()
    print("Aimbot desativado.")
end

-- Função para ativar o NoClip
local function enableNoClip()
    -- Ação para ativar o NoClip, isso desativa a gravidade e permite que o jogador atravesse objetos
    local character = player.Character
    if character and character:FindFirstChild("Humanoid") then
        character.Humanoid.PlatformStand = true
        character.Humanoid:ChangeState(Enum.HumanoidStateType.Physics)
        character:FindFirstChild("HumanoidRootPart").Anchored = true
        for _, part in pairs(character:GetChildren()) do
            if part:IsA("BasePart") then
                part.CanCollide = false
            end
        end
    end
end

-- Função para desabilitar o NoClip
local function disableNoClip()
    -- Ação para desativar o NoClip, restaurando o comportamento normal
    local character = player.Character
    if character and character:FindFirstChild("Humanoid") then
        character.Humanoid.PlatformStand = false
        character.Humanoid:ChangeState(Enum.HumanoidStateType.Physics)
        character:FindFirstChild("HumanoidRootPart").Anchored = false
        for _, part in pairs(character:GetChildren()) do
            if part:IsA("BasePart") then
                part.CanCollide = true
            end
        end
    end
end

-- Criar a interface para alternar Aimbot e NoClip
local screenGui = Instance.new("ScreenGui")
screenGui.Parent = player:WaitForChild("PlayerGui")
screenGui.Name = "AimbotNoClipScript"

local buttonAimbot = Instance.new("TextButton")
buttonAimbot.Size = UDim2.new(0, 200, 0, 50)
buttonAimbot.Position = UDim2.new(0, 100, 0, 100)
buttonAimbot.Text = "Aimbot: Desligado"
buttonAimbot.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
buttonAimbot.TextColor3 = Color3.fromRGB(255, 255, 255)
buttonAimbot.Font = Enum.Font.SourceSans
buttonAimbot.TextSize = 24
buttonAimbot.Parent = screenGui

local buttonNoClip = Instance.new("TextButton")
buttonNoClip.Size = UDim2.new(0, 200, 0, 50)
buttonNoClip.Position = UDim2.new(0, 100, 0, 170)
buttonNoClip.Text = "NoClip: Desligado"
buttonNoClip.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
buttonNoClip.TextColor3 = Color3.fromRGB(255, 255, 255)
buttonNoClip.Font = Enum.Font.SourceSans
buttonNoClip.TextSize = 24
buttonNoClip.Parent = screenGui

-- Conectar funções aos botões
buttonAimbot.MouseButton1Click:Connect(function()
    toggleAimbot()  -- Alternar entre ativar e desativar o Aimbot
    if aimbotEnabled then
        buttonAimbot.Text = "Aimbot: Ligado"
        buttonAimbot.BackgroundColor3 = Color3.fromRGB(0, 255, 0)  -- Cor verde quando ativado
        enableAimbot()  -- Ativar Aimbot
    else
        buttonAimbot.Text = "Aimbot: Desligado"
        buttonAimbot.BackgroundColor3 = Color3.fromRGB(255, 0, 0)  -- Cor vermelha quando desativado
        disableAimbot()  -- Desabilitar Aimbot
    end
end)

buttonNoClip.MouseButton1Click:Connect(function()
    toggleNoClip()  -- Alternar entre ativar e desativar o NoClip
    if noClipEnabled then
        buttonNoClip.Text = "NoClip: Ligado"
        buttonNoClip.BackgroundColor3 = Color3.fromRGB(0, 255, 0)  -- Cor verde quando ativado
        enableNoClip()  -- Ativar NoClip
    else
        buttonNoClip.Text = "NoClip: Desligado"
        buttonNoClip.BackgroundColor3 = Color3.fromRGB(255, 0, 0)  -- Cor vermelha quando desativado
        disableNoClip()  -- Desabilitar NoClip
    end
end)
