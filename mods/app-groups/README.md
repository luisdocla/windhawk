# AppGroups

**Seus Grupos Snap viram um bot�o s� na barra de tarefas.**

## Demonstra��es

**Apps no mesmo grupo**

![Dois apps encaixados e um �nico bot�o na barra de tarefas](assets/apps-em-grupo.gif)

**Reabrir um grupo salvo**

![Reabertura de um grupo salvo pelo menu do AppGroups](assets/restaurar-grupo-salvo.gif)

Voc� encaixa duas ou mais janelas lado a lado e o AppGroups passa a trat�-las
como uma coisa s�: um bot�o com os �cones dos apps, um nome, uma pr�via e um
clique para minimizar ou trazer tudo de volta.

## O que ele faz

- **Um bot�o por grupo.** Os bot�es separados dos apps d�o lugar a um �nico
  bot�o com os �cones sobrepostos.
- **Um clique no grupo todo.** Minimiza ou restaura todas as janelas juntas.
  Minimizar uma delas minimiza as demais.
- **Nome autom�tico.** "Notion & Todoist" ou "App1, App2 & App3", na ordem em
  que as janelas aparecem na tela.
- **Pr�via composta.** A miniatura mostra o grupo com o layout real, sem borda
  amarela de captura.
- **Alt+Tab limpo.** O grupo aparece como um item s� (pode ser desligado).
- **Grupos salvos.** Salve um grupo e reabra os apps j� encaixados com um clique.

## Instala��o

1. No Windhawk, abra **Criar um novo mod** no modo de edi��o.
2. Substitua o conte�do do editor pelo [c�digo completo do AppGroups](app-groups.wh.cpp).
3. Compile e habilite o mod. Encaixe duas ou mais janelas para criar um grupo.

## Como usar

1. Encaixe as janelas como voc� j� faz (arrastando, **Win + setas** ou **Win + Z**).
2. O bot�o do grupo aparece sozinho na barra de tarefas.
3. Para salvar, clique no �cone do AppGroups perto do rel�gio (pode estar na
   seta **^**) e escolha um grupo aberto. A marca indica que ele est� salvo.
4. Para reabrir, escolha o grupo na lista de salvos. Nada abre sozinho quando o
   PC liga.

## Bom saber

- Feito para o **Windows 11** (x64). Ele usa interfaces internas do Windows,
  ent�o uma atualiza��o do sistema pode exigir uma atualiza��o do mod.
- Para reabrir grupos j� encaixados, ligue **Configura��es > Sistema >
  Multitarefa > Quando encaixar uma janela, mostrar o que posso encaixar ao
  lado**.
- O reencaixe autom�tico cobre **metades e quartos** da tela. Em ter�os, 2/3 ou
  tela em p�, as janelas s�o posicionadas e voc� agrupa com **Win + Z**.
- Durante a reabertura o mod move o mouse e usa o teclado por alguns segundos.
  N�o mexa at� terminar.
- Cada grupo salvo guarda at� 6 janelas, e voc� pode salvar at� 32 grupos.
- Janelas minimizadas mostram a �ltima imagem capturada. V�deo protegido e
  jogos podem mostrar apenas o �cone.

## Privacidade

Nada sai do seu computador. O mod n�o acessa a internet. Os grupos salvos ficam
em `%LOCALAPPDATA%\AppGroups`.

---

## English

AppGroups turns each Windows Snap Group into a **single taskbar button** with
stacked app icons, an automatic name, a composite preview and a single Alt+Tab
entry. One click minimizes or restores the whole group. Open groups can be saved
from the AppGroups tray icon and reopened, already snapped, with one click.

Made for Windows 11 x64. Automatic re-snapping covers halves and quarters and
needs snap suggestions enabled in Settings > System > Multitasking; other
layouts are positioned and can be grouped with Win+Z. Don't use the mouse or
keyboard while a group is being reopened. The mod does not access the network.

## Cr�ditos / Credits

Criado por **Luis Carvalho**. Cont�m trechos adaptados de
[hide-snapped](https://github.com/ramensoftware/windhawk-mods/blob/main/mods/hide-snapped.wh.cpp),
de coldfeudal (MIT), e a localiza��o da barra de tarefas se baseia no mod
Mac Island & Dock, de caliberda (GPL-3.0).

Licen�a: [GPL-3.0](LICENSE).
