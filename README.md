# Kauan-hub
Kk
--// vazado por tokinu
-- // discord.gg/brainrotworld > Todos!
-- // serviços
obter_serviço = função(serviço)
    retornar cloneref(game:GetService(service));
fim;
jogadores locais = get_service("Jogadores");
local replicated_storage = get_service("ReplicatedStorage");
local http_service = get_service("HttpService");
local run_service = get_service("RunService");
local user_input_service = get_service("UserInputService");
-- // referências
local local_player = players.LocalPlayer;
local remoto = replicated_storage.Packages.Net["RE/LaserGun_Fire"];
configurações locais = require(replicated_storage.Shared.LaserGunsShared).Settings;
-- // modificações de armas
settings.Radius.Value = 256;
settings.MaxBounces.Value = 9999;
settings.MaxAge.Value = 1e6;
settings.StunDuration.Value = 60;
settings.ImpulseForce.Value = 1e6;
settings.Cooldown.Value = 0;
-- // estados
local lagg_enabled = false;
local last_equipped = false;

-- // === GUI DO TOKINU HUB (TEXTO INFORMATIVO BEM ABAIXO) ===
local screen_gui = Instance.new("ScreenGui");
screen_gui.Name = "Tokinu Hub";
screen_gui.Parent = local_player:WaitForChild("PlayerGui");

local frame = Instance.new("Frame");
frame.Size = UDim2.new(0, 260, 0, 175); -- AINDA MAIS ALTO para maior espaçamento
frame.Position = UDim2.new(0, 40, 0, 60);
frame.BackgroundColor3 = Color3.fromRGB(0, 0, 0);
frame.BackgroundTransparency = 0.4;
frame.Active = true;
frame.Parent = screen_gui;

local corner = Instance.new("UICorner");
canto.RaioDoCanto = UDim.novo(0, 14);
canto.Pai = moldura;

-- LOGOTIPO GROK
local grok_logo = Instance.new("ImageLabel");
grok_logo.Size = UDim2.new(0, 38, 0, 38);
grok_logo.Position = UDim2.new(0, 12, 0, 8);
grok_logo.BackgroundTransparency = 1;
grok_logo.Image = "http://www.roblox.com/asset/?id=18347450507";
grok_logo.ScaleType = Enum.ScaleType.Fit;
grok_logo.Parent = frame;

-- TÍTULO
título local = Instance.new("TextLabel");
título.Tamanho = UDim2.novo(1, -20, 0, 32);
título.Posição = UDim2.new(0, 10, 0, 8);
título.TransparênciaDeFundo = 1;
título.Texto = "Tokinu Hub";
title.TextColor3 = Color3.fromRGB(255, 255, 255);
título.Fonte = Enum.Fonte.GothamBold;
title.TextSize = 19;
título.TextXAlignment = Enum.TextXAlignment.Center;
título.Pai = quadro;

-- BOTÃO MAIOR
botão local = Instance.new("TextButton");
botão.Tamanho = UDim2.novo(1, -30, 0, 70);
button.Position = UDim2.new(0, 15, 0.5, -45); -- Deslocado para cima para liberar espaço abaixo
botão.Texto = "Fps Devorar\nR para ativar";
botão.TextColor3 = Color3.fromRGB(255, 255, 255);
botão.Font = Enum.Font.FredokaOne;
botão.TamanhoDoTexto = 22;
botão.BackgroundColor3 = Color3.fromRGB(0, 0, 0);
botão.BackgroundTransparency = 0.3;
botão.AutoButtonColor = falso;
botão.Pai = quadro;

local button_corner = Instance.new("UICorner");
button_corner.CornerRadius = UDim.new(0, 12);
botão_canto.Pai = botão;

local button_gradient = Instance.new("UIGradient");
botão_gradiente.Cor = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(40, 40, 40)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(60, 60, 60))
});
botão_gradiente.Rotação = 90;
botão_gradiente.Parent = botão;

-- TEXTO INFORMATIVO — BEM ABAIXO (PRÓXIMO AO FINAL)
local info_text = Instance.new("TextLabel");
info_text.Size = UDim2.new(1, -30, 0, 20);
info_text.Position = UDim2.new(0, 15, 0, 130); -- Empurrado MUITO para baixo
info_text.BackgroundTransparency = 1;
info_text.Text = "Equipe a arma laser para ativar";
info_text.TextColor3 = Color3.fromRGB(255, 255, 255);
info_text.Font = Enum.Font.Gotham;
info_text.TextSize = 14;
info_text.TextXAligment = Enum.TextXAligment.Center;
info_text.Parent = frame;

-- // === FUNÇÃO DE ALTERNAR ===
função local toggle_lagger()
    ladder_enabled = não ladder_enabled
    se lagger_enabled então
        botão.Texto = "Fps Devorar\nATIVO"
        botão_gradiente.Cor = ColorSequence.new({
            ColorSequenceKeypoint.new(0, Color3.fromRGB(70, 0, 0)),
            ColorSequenceKeypoint.new(1, Color3.fromRGB(90, 20, 20))
        })
    outro
        botão.Texto = "Fps Devorar\nR para ativar"
        botão_gradiente.Cor = ColorSequence.new({
            ColorSequenceKeypoint.new(0, Color3.fromRGB(40, 40, 40)),
            ColorSequenceKeypoint.new(1, Color3.fromRGB(60, 60, 60))
        })
    fim
fim

-- // Clique no botão
suporte local = falso
botão.MouseButton1Click:Conectar(função()
    se supp então
        suporte = falso
        retornar
    fim
    alternar_atraso()
fim)

-- // TECLA DE ATRIBUTO: Pressione R para alternar
user_input_service.InputBegan:Connect(function(input, gameProcessed)
    Se o jogo for processado, retorne o fim.
    Se input.KeyCode == Enum.KeyCode.R então
        alternar_atraso()
    fim
fim)

-- // arrastável
arrastar local = falso
local drag_input, drag_start, start_pos
local drag_threshold = 6
atualização_ = função(entrada)
    local delta = input.Position - drag_start
    frame.Position = UDim2.new(
        start_pos.X.Scale, start_pos.X.Offset + delta.X,
        start_pos.Y.Scale, start_pos.Y.Offset + delta.Y
    )
fim
attach_ = função(handle)
    handle.InputBegan:Connect(function(input)
        Se input.UserInputType == Enum.UserInputType.MouseButton1 ou input.UserInputType == Enum.UserInputType.Touch então
            arrastar = verdadeiro
            início_arrastar = entrada.Posição
            posição_inicial = quadro.Posição
            entrada_arrastar = nula
            input.Changed:Connect(function()
                se input.UserInputState == Enum.UserInputState.End então
                    arrastar = falso
                fim
            fim)
        fim
    fim)
    handle.InputChanged:Connect(function(input)
        Se input.UserInputType == Enum.UserInputType.MouseMovement ou input.UserInputType == Enum.UserInputType.Touch então
            entrada_arrastar = entrada
        fim
    fim)
fim
anexar_(quadro)
anexar_(botão)
user_input_service.InputChanged:Connect(function(input)
    se arrastar e entrada == drag_input então
        se (input.Position - drag_start).Magnitude > drag_threshold então
            suporte = verdadeiro
        fim
        atualização_(entrada)
    fim
fim)

-- // obter o mais próximo
obter_mais_próximo = função()
    jogador_mais_local
    distância_mais_local = math.huge
    local local_character = local_player.Character
    se não for um caractere local ou não for `local_character.PrimaryPart`, então
        retornar nulo
    fim
    local local_position = local_character.PrimaryPart.Position
    para _, jogador em jogadores:ObterJogadores() faça
        personagem local = jogador.Personagem
        se player ~= local_player e character e character.PrimaryPart então
            distância local = (posição_local - caractere.PrimaryPart.Position).Magnitude
            se distância < distância_mais_curta então
                distância_mais_curta = distância
                jogador_mais_próximo = jogador
            fim
        fim
    fim
    retornar jogador_mais_próximo
fim

-- // principal
run_service.RenderStepped:Connect(function()
    personagem local = jogador_local.Personagem
    Se não for um caractere, retorne ao fim.
    ferramenta local = caractere:FindFirstChildOfClass("Tool")
    local tool_equipped = tool and tool.Name == "Laser Gun"
    se tool_equipped ~= last_equipped então
        último_equipado = ferramenta_equipada
    fim
    se não (lagger_enabled e tool_equipped) então retorne fim
    jogador_alvo_local = obter_mais_próximo()
    se não for jogador_alvo, retorne fim
    local target_char = target_player.Character
    se não (target_char e target_char.PrimaryPart e character.PrimaryPart) então retorne fim
    local pos1, pos2 = character.PrimaryPart.Position, target_char.PrimaryPart.Position
    direção local = (pos2 - pos1).Unidade
    local id = http_service:GenerateGUID(false):lower():gsub("%-", "")
    remoto:DispararServidor(id, pos1, direção, espaço de trabalho:ObterHorárioAgoraDoServidor())
fim)
