

# Sonda a Modelos de Lenguaje para la Detección de Datos de Preentrenamiento
Implementación oficial del artículo principal de la conferencia ACL-2024: [Sonda a Modelos de Lenguaje para la Detección de Datos de Preentrenamiento](https://aclanthology.org/2024.acl-long.86/).

## Resumen
En este estudio, proponemos **utilizar la técnica de sonda para la detección de datos de preentrenamiento** examinando las activaciones internas del modelo. Nuestro método es simple y efectivo, lo que conduce a una detección de datos de preentrenamiento más confiable. Además, proponemos **ArxivMIA**, un nuevo y desafiante benchmark que comprende resúmenes de arXiv de las categorías de Ciencia de la Computación y Matemáticas.
<p align="center">
  <img src="frame_work.png" width="90%" height="90%">
</p>

## ArxivMIA

Para evaluar varios métodos de detección de datos de preentrenamiento en un escenario más desafiante, presentamos ArxivMIA, un nuevo benchmark que comprende resúmenes de los campos de Ciencia de la Computación (CS) y Matemáticas (Math) obtenidos de Arxiv.

- ArxivMIA está disponible en `data/arxiv_mia.jsonl`. 
- También puedes acceder a ArxivMIA directamente en [Hugging Face](https://huggingface.co/datasets/zhliu/ArxivMIA).

```python
from datasets import load_dataset

dataset = load_dataset("zhliu/ArxivMIA")
```

## Sonda a Modelos de Lenguaje para la Detección de Datos de Preentrenamiento

### Configuración

Sigue los siguientes comandos para crear un entorno e instalar las dependencias:
```bash
# TinyLLaMA
bash scripts/tinyllama_probe.sh > logs/tinyllama.log

# OpenLLaMA
bash scripts/openllama_probe.sh > logs/openllama.log
```

## Cita

```bibtex
@misc{liu2024probing,
      title={Probing Language Models for Pre-training Data Detection}, 
      author={Zhenhua Liu and Tong Zhu and Chuanyuan Tan and Haonan Lu and Bing Liu and Wenliang Chen},
      year={2024},
      eprint={2406.01333},
      archivePrefix={arXiv},
      primaryClass={cs.CL}
}
```
