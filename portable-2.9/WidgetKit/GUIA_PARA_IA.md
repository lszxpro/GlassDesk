# Guia para a IA: criar widgets para o GlassDesk

## O arquivo que você deve entregar

Crie um arquivo de texto UTF-8 chamado **nome-do-widget.glasswidget.json**.
Exemplo: `clima-visual.glasswidget.json` (o nome não habilita uma fonte de clima; veja os dados suportados abaixo).
O arquivo deve conter somente JSON válido, sem cercas Markdown, comentários ou vírgulas finais.
Use o exemplo `exemplo-relogio.glasswidget.json` e o esquema `glasswidget.schema.json` deste kit.
Não altere o código do GlassDesk e não entregue C#, HTML, JavaScript, DLL, EXE ou ZIP.
A versão 1 renderiza textos e formas nativos; não aceita imagens, CSS, scripts, áudio, fontes baixadas ou APIs próprias.
Não inclua campos que não estão no esquema, nem a propriedade `$schema` dentro do widget.

## Como a pessoa importa

1. Abra GlassDesk > Importar widgets.
2. Clique em Importar arquivo… e selecione `nome-do-widget.glasswidget.json`.
3. Confira a prévia e clique em Adicionar ao desktop.
4. Posição, dimensões, opacidade e bloqueio podem ser ajustados como nos demais widgets.
5. O widget completo fica incluído nos perfis; o arquivo original não precisa permanecer na mesma pasta.

## Estrutura da raiz

- `version`: sempre 1.
- `name`: nome do widget, de 1 a 70 caracteres.
- `author`: autor, até 100 caracteres; opcional.
- `description`: descrição curta, até 500 caracteres; opcional.
- `width`: largura inteira de 100 a 1000.
- `height`: altura inteira de 70 a 1000.
- `background`: `glass` (padrão), `transparent` ou `solid`.
- `backgroundColor`: cor de fundo para `solid`; padrão `#18212D`.
- `radius`: arredondamento do fundo, 0 a 80; padrão 24.
- `elements`: lista com 1 a 64 elementos. A ordem define a sobreposição: os últimos aparecem na frente.

O arquivo tem limite de 256 KB. Não use valores null, NaN, Infinity ou dimensões negativas.
As coordenadas são pixels lógicos, relativas ao canto superior esquerdo do widget.
Cada elemento deve caber inteiro: x + width <= largura da raiz; y + height <= altura da raiz.
Ao redimensionar no desktop, o GlassDesk escala o desenho e suas áreas clicáveis.

## Elementos

Todos usam `type`, `x`, `y`, `width` e `height`.

### Texto: `type: "text"`

- `text`: texto, até 512 caracteres. Pode conter as variáveis listadas abaixo.
- `fontSize`: 8 a 96; padrão 18.
- `font`: família instalada no Windows; padrão `Segoe UI`. Prefira essa fonte para portabilidade.
- `bold`: true ou false; padrão false.
- `align`: `left`, `center` ou `right`; padrão `left`.
- `color`: cor do texto; padrão `@ink`.
O alinhamento vertical é centralizado no retângulo. Reserve espaço para não truncar o texto.

### Forma: `type: "rectangle"` ou `type: "ellipse"`

- `color`: preenchimento.
- `radius`: raio do retângulo, de 0 a 80; padrão 10. A elipse ignora esse campo.

### Barra: `type: "progress"`

- `source`: `cpu`, `ram`, `battery` ou `value` (padrão).
- `value`: número entre 0 e 100; usado quando source é `value`.
- `color`: parte preenchida; use `@accent`.
- `secondaryColor`: trilho da barra; padrão `#33404D`.
- `radius`: arredondamento do trilho.
CPU/RAM são medições do Windows, compartilhadas com os outros widgets. Sem bateria, a barra de bateria fica vazia.

### Clique opcional

Qualquer elemento pode ter `href` com uma URL HTTPS completa.
Ao clicar, o endereço abre no navegador padrão. Não use comandos, caminhos, URLs file:, javascript: ou outros esquemas.
Uma área sem link permite arrastar o widget. Não cubra a área inteira com links se quiser permitir arrastar.

## Cores

Use `#RRGGBB`, `#AARRGGBB` (alfa primeiro) ou:

- `@ink`: branco claro, para texto principal.
- `@muted`: cinza suave, para texto secundário.
- `@accent`: destaque adaptado à paleta do usuário.
- `@surface`: cor escura de superfície adaptada à paleta.

As cores semânticas de texto são claras; para fundo claro sólido, escolha texto escuro explicitamente.

## Variáveis aceitas em text

| Variável | Conteúdo |
|---|---|
| `{time}` | Hora local HH:mm; inclui segundos se essa opção estiver ligada no GlassDesk |
| `{hour}` | Hora HH |
| `{date}` | Data dd/MM/yyyy |
| `{day}` | Dia da semana em português |
| `{cpu}` | Uso real de CPU, com %; pode mostrar … na primeira amostra |
| `{ram}` | Uso real de RAM, com % |
| `{ramUsed}` | RAM usada em GB |
| `{ramTotal}` | RAM total em GB |
| `{battery}` | Bateria com %; mostra — em PCs sem bateria |

Não invente outras variáveis como clima, música, GPU, URL, arquivo, tarefa ou previsão.
Não simule valores reais com números fixos. Barras decorativas podem usar source=value, com descrição clara.
O GlassDesk consulta métricas aproximadamente a cada 5 segundos. O relógio acompanha as opções globais.

## Checklist antes de entregar

1. Entregue o arquivo real com extensão `.glasswidget.json`.
2. Confira o JSON com `glasswidget.schema.json`.
3. Confira manualmente se todas as coordenadas cabem no widget.
4. Use somente as variáveis e os tipos deste guia.
5. Use dados reais fornecidos pelo GlassDesk quando estiver mostrando métricas.
6. Mantenha o design legível e deixe uma área para arrastar.
7. Explique em uma frase o que o widget mostra e quais áreas abrem links.

## Prompt curto para a pessoa enviar junto deste guia

"Crie um widget para GlassDesk seguindo integralmente GUIA_PARA_IA.md e glasswidget.schema.json.
Quero: [descreva aqui o visual e a função]. Entregue o arquivo nome-do-widget.glasswidget.json pronto para importar.
Use o exemplo como referência de formato e não gere código executável."
