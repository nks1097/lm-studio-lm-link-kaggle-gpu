# LM Studio + LM Link + Kaggle GPU

[![Kaggle](https://kaggle.com/static/images/open-in-kaggle.svg)](https://kaggle.com/kernels/welcome?src=https://github.com/nks1097/lm-studio-lm-link-kaggle-gpu/blob/main/LM_Studio_LM_Link_Kaggle_GPU.ipynb)
[![Download .ipynb](https://img.shields.io/badge/Download-.ipynb-2ea44f.svg)](https://github.com/nks1097/lm-studio-lm-link-kaggle-gpu/releases/download/v1.0.0/LM_Studio_LM_Link_Kaggle_GPU.ipynb)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![LM Studio](https://img.shields.io/badge/LM_Studio-llmster_%2B_lms_CLI-6B4FBB.svg)](https://lmstudio.ai/)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-GGUF_Models-FFD21E.svg?logo=huggingface&logoColor=black)](https://huggingface.co/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

### Execute modelos GGUF utilizando a GPU do Kaggle e conecte-os ao LM Studio Desktop pelo LM Link

Este projeto disponibiliza um notebook desenvolvido em Python para instalar e executar modelos de inteligência artificial no formato GGUF utilizando os recursos de GPU do **Kaggle**, permitindo acessar esses modelos remotamente pelo **LM Studio Desktop** através do **LM Link**.

A proposta é utilizar o poder computacional disponibilizado pelo Kaggle para executar modelos de linguagem que podem exigir mais recursos de hardware do que os disponíveis em um computador pessoal.

Com esse procedimento, o modelo é baixado do Hugging Face, instalado no ambiente remoto do Kaggle (`/tmp/modelos`) e executado utilizando a GPU NVIDIA disponibilizada pela sessão. O LM Studio Desktop, instalado no computador do usuário, funciona como interface para acessar o dispositivo remoto e utilizar o modelo.

O notebook foi desenvolvido para ser genérico e reutilizável. Cada usuário pode escolher seu próprio repositório do Hugging Face, selecionar a quantização desejada, baixar modelos GGUF, configurar o contexto e gerenciar os modelos instalados sem precisar modificar manualmente os identificadores internos da CLI do LM Studio.

[![Download Notebook (.ipynb)](https://img.shields.io/badge/Download_Notebook-.ipynb-2ea44f?style=for-the-badge&logo=jupyter&logoColor=white)](https://github.com/nks1097/lm-studio-lm-link-kaggle-gpu/releases/download/v1.0.0/LM_Studio_LM_Link_Kaggle_GPU.ipynb)

> **Acesso rápido:**
> - **Baixar direto (.ipynb):** [Clique aqui para baixar `LM_Studio_LM_Link_Kaggle_GPU.ipynb`](https://github.com/nks1097/lm-studio-lm-link-kaggle-gpu/releases/download/v1.0.0/LM_Studio_LM_Link_Kaggle_GPU.ipynb)
> - **Abrir no Kaggle:** [Importar e abrir no Kaggle](https://kaggle.com/kernels/welcome?src=https://github.com/nks1097/lm-studio-lm-link-kaggle-gpu/blob/main/LM_Studio_LM_Link_Kaggle_GPU.ipynb)
> - **Visualizar código no GitHub:** [`LM_Studio_LM_Link_Kaggle_GPU.ipynb`](LM_Studio_LM_Link_Kaggle_GPU.ipynb)

---

## 1. Objetivo do projeto

O objetivo é permitir que qualquer pessoa com acesso ao Kaggle e ao LM Studio possa utilizar modelos GGUF remotamente, aproveitando os recursos computacionais disponibilizados pelo ambiente do Kaggle.

Normalmente, para executar modelos grandes localmente, é necessário possuir uma GPU com memória suficiente para armazenar os pesos do modelo, além de memória RAM disponível para o contexto, cache e demais operações da inferência.

Com este projeto, parte dessa infraestrutura passa a ser fornecida pelo Kaggle.

O notebook automatiza as principais operações necessárias para configurar o ambiente remoto, incluindo:

- Verificação de Python, GPU NVIDIA (`nvidia-smi`) e espaço disponível em disco.
- Instalação do serviço LM Studio em modo headless (`llmster`).
- Instalação e configuração da CLI `lms`.
- Inicialização do serviço remoto (`lms daemon up`).
- Autenticação da conta LM Studio (`lms login`).
- Ativação do LM Link (`lms link enable` / `lms link status`).
- Consulta de repositórios no Hugging Face.
- Identificação de arquivos GGUF disponíveis.
- Seleção de quantizações.
- Download de modelos e arquivos divididos em shards para `/tmp/modelos`.
- Importação dos modelos para o catálogo do LM Studio via links simbólicos.
- Seleção automática dos modelos instalados (`lms ls --llm --json`).
- Carregamento e descarregamento de modelos.
- Configuração do tamanho do contexto (`--context-length`).
- Verificação de memória, armazenamento (`/kaggle/working` e `/tmp/modelos`) e conexão.
- Gerenciamento visual (`ipywidgets`) dos modelos carregados e arquivos baixados.

---

## 2. Como funciona a arquitetura

O funcionamento utiliza três componentes principais:

**Kaggle**

É o ambiente remoto onde o serviço LM Studio é instalado e onde o modelo GGUF é carregado para execução. A GPU, a memória RAM e o armazenamento disponíveis dependem das cotas e da configuração da sessão do Kaggle.

**LM Studio / llmster**

É o serviço responsável por reconhecer, carregar, descarregar e executar os modelos GGUF no ambiente remoto. A CLI `lms` permite controlar esse serviço por meio de comandos.

**LM Studio Desktop + LM Link**

É a interface instalada no computador pessoal. O LM Link permite conectar o computador à instância remota do Kaggle, possibilitando acessar os modelos disponibilizados pelo dispositivo remoto.

### Fluxo de funcionamento

1. O usuário importa/abre o notebook no Kaggle com **GPU NVIDIA** e **Internet** habilitados.
2. O notebook instala o serviço LM Studio (`llmster` e `lms`).
3. O usuário autentica a sessão remota.
4. O LM Link é habilitado.
5. O notebook consulta o Hugging Face e identifica os arquivos GGUF.
6. O usuário escolhe o modelo e a quantização.
7. Os arquivos são baixados para `/tmp/modelos` no Kaggle.
8. O modelo é importado e registrado no LM Studio remoto.
9. O modelo é carregado na memória da GPU e/ou RAM.
10. O LM Studio Desktop localiza o dispositivo remoto pelo LM Link.
11. O usuário utiliza o modelo remotamente através do LM Studio Desktop.

**Importante:** a inferência acontece no ambiente do Kaggle. O LM Studio Desktop funciona como cliente para acessar o modelo remoto. O computador pessoal não precisa armazenar os pesos do modelo que está sendo executado no Kaggle.

---

## 3. Requisitos e configurações obrigatórias do Kaggle

Antes de executar o notebook, é necessário possuir:

- Uma conta Kaggle com acesso a notebooks e aceleradores GPU.
- **Settings → Accelerator:** selecione uma **GPU NVIDIA** disponível na sua cota.
- **Notebook options / Settings → Internet:** **habilitado (ON)** — sem acesso à internet, a instalação do LM Studio e os downloads do Hugging Face não funcionarão.
- LM Studio Desktop instalado no computador e conectado à mesma conta LM Studio usada no Kaggle.
- Uma conta LM Studio com acesso ao recurso **LM Link**.
- Um repositório do Hugging Face contendo arquivos no formato `.gguf`.
- Espaço livre em disco suficiente para o modelo e todos os seus shards.

### Sobre diretórios e limites da sessão Kaggle

- `/kaggle/input` é destinado a datasets anexados e é **somente leitura**.
- Este notebook grava downloads de modelos em **`/tmp/modelos`** (armazenamento temporário da sessão).
- A sessão Kaggle pode ser encerrada por limites de tempo, inatividade ou recursos; o LM Link permanece acessível apenas enquanto o serviço remoto e a sessão estiverem ativos.

---

## 4. Instalação e configuração do LM Studio

O notebook instala o serviço LM Studio em modo headless, utilizando o `llmster`, dispensando interface gráfica dentro do Kaggle.

Entre os comandos da CLI `lms` utilizados estão:

- `lms daemon up`: inicia o serviço LM Studio.
- `lms login`: inicia o processo de autenticação.
- `lms link enable`: habilita o LM Link.
- `lms link status`: consulta o estado do LM Link.
- `lms ls`: apresenta os modelos reconhecidos pelo LM Studio.
- `lms load`: carrega um modelo.
- `lms ps`: apresenta os modelos atualmente carregados.
- `lms unload`: descarrega modelos da memória.

---

## 5. Autenticação e conexão pelo LM Link

A autenticação utiliza o fluxo oficial da CLI do LM Studio:

1. O notebook executa `lms login`, exibindo um link ou código de pareamento.
2. Abra o endereço no navegador do computador ou celular.
3. Entre na conta LM Studio (ou crie uma) e autorize a sessão remota.
4. Retorne ao Kaggle e aguarde a conclusão da autenticação.
5. O notebook habilita o LM Link e verifica o estado da conexão.

Para que a comunicação funcione, o LM Studio Desktop também deve estar autenticado na mesma conta e com acesso ao recurso LM Link.

**Segurança:** nunca publique códigos de autenticação, links temporários de pareamento ou informações privadas da sua conta.

---

## 6. Download de modelos pelo Hugging Face

Na etapa de seleção, informe o repositório desejado no formato:

`autor/nome-do-repositorio` (ou a URL completa do Hugging Face).

O notebook consulta os arquivos `.gguf` disponíveis e apresenta uma lista numerada para escolha.

### Repositórios públicos e privados

- **Públicos:** não exigem token Hugging Face.
- **Privados ou *gated*:** solicitam token com permissão de leitura durante a execução (sem gravar o token no código).

### Seleção de quantizações

Exemplos comuns suportados conforme disponibilidade do repositório:
`Q2_K`, `Q3_K_S`, `Q3_K_M`, `Q4_0`, `Q4_K_M`, `Q5_K_M`, `Q6_K`, `Q8_0`, `IQ2_XS`, `IQ3_S`, `IQ4_XS`.

---

## 7. Modelos divididos em shards

Modelos grandes frequentemente são divididos em shards (ex.: `modelo-00001-of-00003.gguf`, `modelo-00002-of-00003.gguf`).

O notebook identifica a divisão, baixa todas as partes necessárias para `/tmp/modelos/autor__repositorio/`, cria links simbólicos para **todos os shards** no diretório de destino do LM Studio e verifica se todos os links constam como `[OK]` antes do carregamento.

> **Nota:** não selecione arquivos auxiliares `mmproj` como modelo principal.

---

## 8. Importação e carregamento no LM Studio

Após o download e importação via link simbólico, o notebook consulta:

`lms ls --llm --json`

e exibe uma lista suspensa com os modelos reconhecidos, evitando que você tenha que digitar manualmente o `modelKey`.

### Configuração do contexto (`--context-length`)

- **Campo vazio:** utiliza o padrão do modelo.
- **Valor numérico inteiro positivo:** aplica o tamanho de contexto via `--context-length`.
- **Valor inválido:** interrompe a operação para evitar configurações incorretas.

---

## 9. Utilização pelo LM Studio Desktop e API local

1. Mantenha a sessão do Kaggle conectada e o modelo carregado (`lms ps`).
2. Abra o LM Studio Desktop no computador na mesma conta.
3. Acesse a área de dispositivos remotos / **LM Link**, localize a sessão do Kaggle e selecione o modelo.

Se desejar usar a API local no seu computador após selecionar o modelo remoto no LM Studio Desktop, inicie o servidor **no PC** (`lms server start --port 1234`) e teste com `curl http://localhost:1234/v1/models` no próprio computador.

---

## 10. Gerenciamento de memória e armazenamento

O notebook inclui um painel visual (`ipywidgets`) na **Etapa 13** para:

- Consultar modelos carregados (`lms ps`) e instalados (`lms ls --llm`).
- Descarregar modelos individuais ou todos (`DESCARREGAR` para confirmar).
- Excluir pastas específicas de modelos em `/tmp/modelos` (`EXCLUIR` para confirmar).
- Consultar espaço livre em `/kaggle/working` e `/tmp/modelos`.

---

## 11. Solução de problemas

| Sintoma ou mensagem | Verificação / solução |
|---|---|
| `nvidia-smi` não encontrado | Em **Settings → Accelerator**, selecione GPU e reinicie a sessão. |
| Download ou instalação falha sem rede | Em **Settings**, confirme que **Internet** está habilitada. |
| `You do not have access to LM Link` | Conta sem acesso habilitado ao LM Link; verifique o plano/permissões na conta LM Studio. |
| `Failed to load GGUF split` | Execute novamente a Etapa 7 para garantir os links simbólicos de todos os shards (`[OK]`). |
| `Target file already exists` | O modelo já pode estar importado; confira `lms ls` e selecione na Etapa 8. |
| Erro de VRAM/RAM ao carregar | Descarregue outros modelos, escolha uma quantização menor e/ou reduza o contexto. |
| Kaggle encerrou a sessão | A sessão e `/tmp` são temporários; reconecte e execute as etapas novamente. |

---

## 12. Referências oficiais

- [LM Studio](https://lmstudio.ai/)
- [Documentação da CLI `lms`](https://lmstudio.ai/docs/cli)
- [LM Link](https://lmstudio.ai/docs/developer/core/lmlink)
- [Dispositivos LM Link](https://lmstudio.ai/docs/lmlink/basics/add-device)
- [Hugging Face Hub](https://huggingface.co/docs/huggingface_hub/guides/download)
- [Kaggle Notebooks](https://www.kaggle.com/code)

---

## 13. Aviso e responsabilidade

Este projeto é independente, comunitário e disponibilizado para fins educacionais e experimentais. Não possui vínculo oficial, patrocínio ou endosso do LM Studio, Kaggle, Google ou Hugging Face.

O usuário é responsável por respeitar as licenças, cotas da plataforma e termos de uso dos modelos utilizados. Não compartilhe tokens ou códigos de pareamento no GitHub.

---

## Licença

Distribuído sob a licença **MIT**. Consulte o arquivo [LICENSE](LICENSE) para mais informações.
