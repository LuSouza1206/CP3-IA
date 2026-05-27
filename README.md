# CNNs são realmente invariantes?

Estudo experimental sobre robustez de CNNs a transformações visuais, usando PyTorch e MNIST.

## Integrantes

- Kaio Vinicius Meireles Alves - RM553282
- Lucas Alves de Souza -  RM553956

## O que está aqui

`CP3.ipynb` — notebook completo com implementação, experimentos e análise.

**4 arquiteturas:** SimpleCNN, DeepCNN, DropoutCNN, NoPoolCNN  
**2 condições de treino:** com e sem data augmentation  
**6 conjuntos de teste:** original, translação, rotação, ruído, contraste, combinado

## Como rodar

```bash
pip install torch torchvision matplotlib pandas
jupyter notebook CP3.ipynb
```

O dataset MNIST é baixado automaticamente na primeira execução.
