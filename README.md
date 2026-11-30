Campus Acessível: Navegação Inclusiva com Inteligência Artificial

Aplicação web que ajuda pessoas com deficiência visual a se orientarem dentro de um campus. O usuário tira uma foto com o celular, a inteligência artificial reconhece o local onde ele está e o sistema o guia até o destino com instruções faladas, sem depender de GPS nem de infraestrutura cara.

Projeto de extensão desenvolvido por Daniel Souza Coelho, sob coordenação de Nelson Nascimento Junior. Apresentado na Feicitec e na CONEMAC.

🔗 Demonstração: adicione aqui o link do site (GitHub Pages)

Como funciona
Andar: o usuário diz em voz alta em qual andar está (por exemplo, "primeiro" ou "térreo").
Destino: o usuário diz para onde quer ir.
Localização: o usuário tira uma foto do ambiente e a IA identifica o local.
Guia: o sistema calcula o melhor caminho e fala a próxima instrução, com direção e referências físicas, como piso tátil, corrimão e parede.

A cada nova foto, o sistema confirma a posição e atualiza a instrução.

Principais recursos
Reconhecimento por imagem com três redes neurais independentes, uma por andar (Z0, Z1 e Z2), treinadas com mais de 1000 fotos do campus.
Mapa em grafo com cálculo de rota pelo algoritmo A*, com peso extra no eixo Z para priorizar caminhos planos.
Filtro topológico (Sensor Fusion): cruza a leitura bruta da câmera com a planta do campus e descarta saltos impossíveis no mapa.
Estabilização: bônus de probabilidade para corredores vizinhos da posição atual e exigência de 3 quadros consistentes para validar uma troca de local.
Instruções com referências físicas: direções (em frente, esquerda, direita), piso tátil, corrimão e contagem de passos.
Instruções com contexto: o mesmo trecho pode receber orientações diferentes conforme o local de onde o usuário veio.
Instruções passo a passo: o sistema fala um passo e aguarda o usuário dizer "pronto".
Voz: síntese de voz em português (pt-BR) e comandos falados como "onde estou", "repetir" e "cancelar".
Navegação por gestos: um toque aciona o microfone e dois toques rápidos acionam a câmera.
Feedback tátil e sonoro: vibrações e bipes rítmicos para sinalizar curvas e escadas.
Compatibilidade com leitores de tela (VoiceOver) e ajustes para Safari/iOS.
Tecnologias
Área	Tecnologia
Interface	HTML semântico, CSS e JavaScript puro
Visão computacional	Teachable Machine e TensorFlow.js
Rotas	Grafo e algoritmo A*
Voz	Web Speech API (SpeechSynthesis e SpeechRecognition)
Acessibilidade	Diretrizes do eMAG, VoiceOver, vibração e bipes
Como usar
Abra o site em um celular, de preferência com Chrome (Android) ou Safari (iOS).
Toque em Iniciar sistema e aguarde o carregamento das redes neurais.
Permita o acesso à câmera e ao microfone quando o navegador pedir.
Diga o andar, depois o destino, e tire a foto para se localizar.

Para rodar localmente, basta baixar o repositório e abrir o arquivo index.html em um servidor local (por exemplo, python -m http.server). Câmera e microfone exigem HTTPS ou localhost.

Estrutura do mapa

O mapa fica no objeto locais, em que cada ponto é um nó do grafo:

js
"Rampa maior": {
  x: 443, y: 369, z: 0,                 // coordenadas (z = andar)
  vizinhos: ["Caminho entrada", "Rampa menor", "Centro"],
  silencioso: false,                    // true = ponto de passagem que a IA não precisa reconhecer
  tipo: "rampa", corrimao: "esquerda"   // propriedades opcionais
}

As instruções faladas ficam em dois mapas:

instrucoesManuais, no formato "ORIGEM|DESTINO", com a frase de cada trecho.
instrucoesComContexto, no formato "ANTERIOR|ATUAL|PROXIMO", que tem prioridade quando a orientação depende de onde o usuário veio.

Trechos sem instrução cadastrada usam um texto genérico ("Siga para X").

Limitações

O Campus Acessível não é um GPS, e isso define seus limites:

Locais muito parecidos (rampas, escadas) e espaços muito amplos oferecem poucos elementos que diferenciem um ponto do outro, o que dificulta o reconhecimento.
Início no meio do caminho: em espaços amplos, se o sistema for iniciado fora de um ponto conhecido, ele não consegue dar uma instrução exata.
Portas de salas de aula são muito parecidas entre si, e a IA tem dificuldade de diferenciá-las.
Próximos passos
Identificadores visuais no chão (pinturas com padrões de alto contraste) em rampas, escadas e áreas amplas.
Identificação visual em cada porta de sala de aula.
Pontos de ancoragem nos espaços amplos, onde o usuário confirma a posição antes de ser guiado.
Ampliar a validação com pessoas com deficiência visual.
