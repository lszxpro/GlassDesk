🇧🇷 **Português** | [🇺🇸 English](README.en.md)

# GlassDesk (v2.9 portátil)

Aplicativo portátil para Windows que adiciona widgets translúcidos no estilo Liquid Glass, Dynamic Island, um Quick Launcher compacto e ajustes visuais opcionais e reversíveis para a barra de tarefas e janelas do sistema.


<img width="1242" height="882" alt="image" src="https://github.com/user-attachments/assets/2ea71857-bc7b-4aa7-ab70-9ce11a0a2522" />

## O que já funciona

### Widgets e perfis
- **Biblioteca de widgets Liquid Glass**: inclui Texto e relógio (estilos Referência, Moderno, Contorno, Editorial, Terminal e Serifado recortado), Barra de pesquisa (Brave por padrão ou Google), Barra lateral de atalhos (até 12 apps, pastas ou links HTTPS), entre outros.
- **Redimensionamento livre**: arraste bordas e cantos ou defina medidas exatas pelo menu de contexto (`Dimensões exatas…`).
- **Perfis de layout**: salva e restaura widgets, posições, tamanhos, estilos e preferências em `%LOCALAPPDATA%\GlassDesk\profiles`, criando um backup automático (`Antes da troca`) antes de carregar outro perfil.
- **Importação de widgets (`.glasswidget.json`)**: permite importar widgets personalizados com prévia antes de adicionar ao desktop. A pasta `WidgetKit/` traz um guia para criar novos widgets com IA (`GUIA_PARA_IA.md`), um arquivo de exemplo (`exemplo-relogio.glasswidget.json`) e o esquema de validação (`glasswidget.schema.json`).

### Dynamic Island
- Barra flutuante opcional que aparece ao aproximar o mouse da posição salva (com opção de manter sempre visível).
- Exibe hora/data, player de música local do GlassDesk, CPU/RAM, modo foco do GlassDesk, bateria/energia e texto próprio.
- Não lê notificações de outros aplicativos nem inicia áudio sozinha.

### Quick Launcher compacto
- Campo de busca discreto acima da barra de tarefas do monitor onde está o cursor.
- Busca aplicativos do menu Iniciar, pastas, até 12 favoritos configuráveis e arquivos/pastas recentes locais do Windows (opcional, sem ler conteúdo dos arquivos nem incluir caminhos de rede).
- Pesquisa web opcional com Brave ou Google.

### Central de som e rede + ajustes opcionais do Windows
Todas as alterações externas vêm desativadas em configurações novas e são revertidas ao desativar a opção ou fechar o GlassDesk normalmente:
- **Central Liquid Glass**: volume e mudo da saída padrão, brilho em monitores compatíveis com `WmiMonitorBrightness`, detalhes locais de rede (IP, DNS, link) e conexão em redes Wi-Fi já salvas.
- **Taskbar e janelas**: cantos arredondados na barra de tarefas e em janelas não maximizadas, material translúcido/blur nativo para Explorador de Arquivos e Configurações do Windows (com interruptores independentes e botão para desligar todo o blur), além de sobreposição reversível do ícone do Iniciar.
- **Menu GlassDesk**: menu de busca opcional para atalhos do menu Iniciar, mantendo o Iniciar nativo intacto.
- **Temas de vidro**: Wallpaper, Grafite, Oceano, Rosa e Gelo.

## Atalhos e controles

| Atalho / Ação | O que faz |
| :--- | :--- |
| `Ctrl + Alt + K` | Abre ou fecha o Quick Launcher (configurável nas opções) |
| `Ctrl + Alt + Espaço` | Abre ou fecha o Menu GlassDesk (quando ativado) |
| `Setas` / `Roda do mouse` | Navega pelos resultados do Quick Launcher ou redes salvas |
| `Enter` | Abre o item selecionado ou envia a busca |
| `Esc` ou clique fora | Fecha o Quick Launcher, a Central ou o Menu GlassDesk |
| `Setas Esquerda / Direita` | Ajusta o volume dentro da Central Liquid Glass |
| `Botão direito` no widget | Abre opções de personalização, buscador e dimensões exatas |

## Como rodar

### Requisitos
- Windows com **.NET 10.0 Desktop Runtime** (`Microsoft.WindowsDesktop.App` 10.0.0).

### Execução portátil
1. Baixe ou extraia esta pasta mantendo `GlassDesk.exe`, os arquivos `.dll`/`.json` e a pasta `WidgetKit/` juntos.
2. Execute `GlassDesk.exe`.
3. Use o painel principal ou o ícone na bandeja do sistema para adicionar widgets, ativar a Dynamic Island, configurar o Quick Launcher ou ligar os efeitos opcionais do Windows.

## Estrutura desta pasta

- `GlassDesk.exe` / `GlassDesk.dll` — executável portátil compilado em .NET 10.
- `WidgetKit/` — guia para criar widgets com IA, exemplo pronto e JSON Schema da versão 1.
- `LEIA-ME.txt` — histórico detalhado de recursos e mudanças (versões 1.6 a 2.9).

## Observações

- Os efeitos de transparência e blur usam recursos nativos do Windows, sem baixar componentes de terceiros.
- O brilho na Central só fica ativo em monitores que expõem `WmiMonitorBrightness`.
- Caso o Windows Explorer seja reiniciado, basta reativar os efeitos da barra de tarefas no painel para capturar a nova instância.
