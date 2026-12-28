# Conflict Alert

Aviso de conflito entre dois aviões.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/Conflict-Alert/releases/latest) · [Manual em PDF](manual/Conflict-Alert-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Conflict-Alert/total?label=downloads)

![Conflict Alert](images/conflict-alert.png)

## Instalar e usar, em resumo

1. Descarrega [`Conflict-Alert-Quick.exe`](https://github.com/pmlgdfp/Conflict-Alert/releases/latest/download/Conflict-Alert-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. A janela aparece no radar. Escreve `.LFRSTCA` e carrega em <kbd>Enter</kbd> para a fechar ou voltar a abrir.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

O **Conflict Alert** avisa quando dois aviões perdem, ou vão perder, a separação.

### Para que serve

- Ver logo qual é o par em risco.
- Incluir também os voos VFR.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/Conflict-Alert/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Conflict-Alert-Quick.exe`](https://github.com/pmlgdfp/Conflict-Alert/releases/latest/download/Conflict-Alert-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`Conflict-Alert-Setup.exe`](https://github.com/pmlgdfp/Conflict-Alert/releases/latest/download/Conflict-Alert-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`Conflict-Alert.zip`](https://github.com/pmlgdfp/Conflict-Alert/releases/latest/download/Conflict-Alert.zip) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Conflict-Alert.dll`](https://github.com/pmlgdfp/Conflict-Alert/releases/latest/download/Conflict-Alert.dll) | Só o plugin. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **Conflict-Alert-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope: o **Conflict Alert** já está ligado em todos os perfis do pacote da tua vACC.

> [!TIP]
> Para tirar, abre outra vez o **Conflict-Alert-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal, com o instalador

1. Fecha o EuroScope.
2. Abre **Conflict-Alert-Setup.exe**.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim. Depois liga o plugin no EuroScope, como está mais abaixo.

### À mão

1. Fecha o EuroScope.
2. Copia **Conflict-Alert.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Linhas das definições

Só à mão. O rápido e o instalador já as juntam.

Assim o TopSky toca um som, avisa também entre aviões que ninguém controla e olha para os próximos 80 segundos.

| Ficheiro | Onde | O que escrever |
|---|---|---|
| `TopSkySettingsLocal.txt` (pasta do TopSky) | No princípio | `STCA_AlertSound=1` `STCA_Uncontrolled=1` `STCA_UseCFL=0` `STCA_LinPred_PredictionTime=80` |

### Ligar o plugin no EuroScope

Só no modo normal e à mão. O rápido já faz isto.

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Conflict-Alert.dll**.
3. Clica em **Conflict Alert** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** abre o **Conflict-Alert-Quick.exe** da versão nova, ou fecha o EuroScope e instala por cima. As posições das janelas ficam guardadas.

**Tirar:** abre o **Conflict-Alert-Quick.exe** outra vez e responde **Sim**. À mão: em **OTHER SET** > **Plug-ins...**, escolhe **Conflict Alert**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava.

## A janela

### Dois aviões em conflito

![Dois aviões em conflito](images/conflict-alert-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Sino por cima do indicativo. |
| **2** | Moldura vermelha à volta da etiqueta. |
| **3** | Símbolo, rasto e linha da etiqueta a vermelho. |
| **4** | Linha com o sítio onde o avião está daqui a 1 minuto. |

### Quando avisa

| O que se vê | Significado |
|---|---|
| **IFR / IFR, VFR / IFR** | Menos de 1000 ft e de 3 NM (5 NM acima de FL095), agora ou nos próximos 80 segundos. |
| **VFR / VFR** | Menos de 500 ft e de 1 NM, nos próximos 40 segundos. |

## Passo a passo

### Quando o aviso aparece

1. Olha para os dois aviões a vermelho.
2. Dá a instrução que separa os dois.
3. O vermelho sai sozinho quando a separação volta.

> [!WARNING]
> Sem plano de voo, o avião conta como VFR. Os que estão no chão, a aterrar ou a descolar não contam.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRSTCA` | Liga ou desliga a parte dos VFR. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Conflict-Alert/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `core/parts.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Conflict-Alert
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
