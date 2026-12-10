# AppGroups

**Janelas lado a lado viram um só grupo na barra de tarefas.**

## Demonstrações

**Apps no mesmo grupo**

![Dois apps encaixados e um único botão na barra de tarefas](assets/apps-em-grupo.gif)

**Reabrir um grupo salvo**

![Reabertura de um grupo salvo pelo menu do AppGroups](assets/restaurar-grupo-salvo.gif)

Você encaixa duas ou mais janelas lado a lado e o AppGroups passa a tratá-las
como uma coisa só: um botão com os ícones dos apps, um nome, uma prévia e um
clique para minimizar ou trazer tudo de volta.

## O que ele faz

- **Um botão por grupo.** Os botões separados dos apps dão lugar a um único
  botão com os ícones sobrepostos.
- **Um clique no grupo todo.** Minimiza ou restaura todas as janelas juntas.
  Minimizar uma delas minimiza as demais.
- **Nome automático.** "Notion & Todoist" ou "App1, App2 & App3", na ordem em
  que as janelas aparecem na tela.
- **Prévia composta.** A miniatura mostra o grupo com o layout real, sem borda
  amarela de captura.
- **Alt+Tab limpo.** O grupo aparece como um item só (pode ser desligado).
- **Grupos salvos.** Salve um grupo e reabra os apps já encaixados com um clique.

## Instalação

1. No Windhawk, abra **Criar um novo mod** no modo de edição.
2. Substitua o conteúdo do editor pelo [código completo do AppGroups](app-groups.wh.cpp).
3. Compile e habilite o mod. Encaixe duas ou mais janelas para criar um grupo.

## Como usar

1. Encaixe as janelas como você já faz (arrastando, **Win + setas** ou **Win + Z**).
2. O botão do grupo aparece sozinho na barra de tarefas.
3. Para salvar, clique no ícone do AppGroups perto do relógio (pode estar na
   seta **^**) e escolha um grupo aberto. A marca indica que ele está salvo.
4. Para reabrir, escolha o grupo na lista de salvos. Nada abre sozinho quando o
   PC liga.

## Bom saber

- Feito para o **Windows 11** (x64). Ele usa interfaces internas do Windows,
  então uma atualização do sistema pode exigir uma atualização do mod.
- Para reabrir grupos já encaixados, ligue **Configurações > Sistema >
  Multitarefa > Quando encaixar uma janela, mostrar o que posso encaixar ao
  lado**.
- O reencaixe automático cobre **metades e quartos** da tela. Em terços, 2/3 ou
  tela em pé, as janelas são posicionadas e você agrupa com **Win + Z**.
- Durante a reabertura o mod move o mouse e usa o teclado por alguns segundos.
  Não mexa até terminar.
- Cada grupo salvo guarda até 6 janelas, e você pode salvar até 32 grupos.
- Janelas minimizadas mostram a última imagem capturada. Vídeo protegido e
  jogos podem mostrar apenas o ícone.

## Privacidade

Nada sai do seu computador. O mod não acessa a internet. Os grupos salvos ficam
em `%LOCALAPPDATA%\AppGroups`.

---

## English

AppGroups turns windows you snap side by side into a **single taskbar button** with
stacked app icons, an automatic name, a composite preview and a single Alt+Tab
entry. One click minimizes or restores the whole group. Open groups can be saved
from the AppGroups tray icon and reopened, already snapped, with one click.

Made for Windows 11 x64. Automatic re-snapping covers halves and quarters and
needs snap suggestions enabled in Settings > System > Multitasking; other
layouts are positioned and can be grouped with Win+Z. Don't use the mouse or
keyboard while a group is being reopened. The mod does not access the network.

## Créditos / Credits

Criado por **Luis Carvalho**. Contém trechos adaptados de
[hide-snapped](https://github.com/ramensoftware/windhawk-mods/blob/main/mods/hide-snapped.wh.cpp),
de coldfeudal (MIT), e a localização da barra de tarefas se baseia no mod
Mac Island & Dock, de caliberda (GPL-3.0).

Licença: [GPL-3.0](LICENSE).
