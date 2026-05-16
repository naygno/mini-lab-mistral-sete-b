# Laboratório: Uso de LLMs no Google Colab

Este repositório apresenta um experimento simples de utilização de **Modelos de Linguagem de Grande Porte (LLMs)** em ambiente gratuito do **Google Colab**, aproveitando as GPUs disponibilizadas pelo Google.

## Objetivo
Demonstrar como:
- Instalar bibliotecas necessárias para rodar LLMs.
- Carregar um modelo open source poderoso (Mistral 7B Instruct).
- Executar tarefas de geração de texto diretamente na GPU do Colab.

## Passo a Passo

1. **Abrir um notebook no Colab**
   - Acesse [Google Colab](https://colab.research.google.com/) e crie um novo notebook.

2. **Instalar dependências**
   ```python
   !pip install transformers accelerate sentencepiece
   ```

3. **Carregar o modelo Mistral 7B Instruct**
   ```python
   from transformers import pipeline

   generator = pipeline("text-generation", model="mistralai/Mistral-7B-Instruct-v0.2")
   ```

4. **Executar uma tarefa de geração de texto**
   ```python
   res = generator(
       "Explique em poucas palavras o que é inteligência artificial:",
       max_length=150
   )
   print(res[0]["generated_text"])
   ```

## Resultado Esperado
- O modelo Mistral 7B será carregado na GPU do Colab.
- A saída mostrará um texto gerado automaticamente em resposta ao prompt fornecido.

## Observações
- O Colab gratuito oferece GPUs como T4 ou P100, suficientes para rodar modelos de até 7B parâmetros com quantização.
- Modelos maiores (13B, 70B) podem não caber na memória disponível.
- Para sessões mais longas e GPUs mais rápidas, considere o **Colab Pro**.
- Este laboratório é apenas uma demonstração prática; para uso em produção, recomenda-se configurar ambientes dedicados.
