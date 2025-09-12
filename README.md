
# YOLOv5 Object Detection no Google Colab

Este repositório fornece uma implementação simples de detecção de objetos utilizando o modelo **YOLOv5** no Google Colab.  
O código permite que você faça upload de uma imagem e visualize as caixas delimitadoras e os rótulos dos objetos detectados.

---

## Como Usar

### 1. Abrir no Google Colab
Você pode executar este código diretamente no Google Colab sem precisar clonar nada.  
Basta criar um notebook novo e colar os comandos abaixo.

---

### 2. Instalar Dependências
No início do notebook, execute:

```bash
!pip uninstall -y yolov5 huggingface-hub
!pip install --upgrade huggingface-hub>=0.34.0
!pip install git+https://github.com/ultralytics/yolov5.git
!pip install torch matplotlib Pillow


Isso garante que você use a versão mais atual do YOLOv5 sem conflitos de dependências.

3. Carregar o Modelo e Fazer Upload da Imagem

Exemplo de uso no Colab:

import torch
from google.colab import files
from PIL import Image
import matplotlib.pyplot as plt

# Carregar modelo pré-treinado (YOLOv5s)
model = torch.hub.load('ultralytics/yolov5', 'yolov5s')

# Upload de imagem
uploaded = files.upload()
img_path = list(uploaded.keys())[0]

# Rodar detecção
results = model(img_path)

# Exibir resultados
results.show()  # abre imagem anotada


4. Exemplo de Saída

📦 Dependências

yolov5 (via GitHub, atualizado)

torch

matplotlib

Pillow

google.colab

⚙️ Como Funciona

Carregamento do Modelo: o modelo YOLOv5 pré-treinado (yolov5s) é carregado diretamente do repositório oficial.

Upload de Imagem: você pode carregar imagens do seu computador para o Colab.

Detecção de Objetos: o modelo faz a inferência e retorna caixas delimitadoras e rótulos.

Exibição: o resultado é exibido com bounding boxes e labels.

🤝 Contribuição

Se você tiver sugestões ou melhorias, abra uma issue ou envie um pull request.

📄 Licença

Este projeto está licenciado sob a Licença MIT - consulte o arquivo LICENSE para mais detalhes.



