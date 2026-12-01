[![arckhe-da-ideia-ao-app-v6 — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-da-ideia-ao-app-v6/)

# Da Ideia ao App v6

**Desenvolva com IA, passo a passo.** Curso aberto e gratuito do ARCKHÉ AI, em português: 24 aulas, seis módulos, aplicativo pessoal de treino e kit editável.

Abra `index.html` para a apresentação e `curso.html` para estudar. O laboratório fica em `pratica/index.html`. Os registros do laboratório ficam no navegador; não há contas, colaboração, sincronização ou proteção multiusuário. Use somente dados fictícios.

## Percurso

1. Definir uma ideia e seus critérios.
2. Construir e preservar a primeira versão.
3. Entender tela, regras e armazenamento.
4. Testar funções, limites e correções.
5. Analisar dados e permissões para uma expansão futura.
6. Preparar publicação, operação e próxima versão.

Leitura no celular; edição no computador. A configuração inicial de um agente de programação é separada do tempo das aulas. Quem ainda não tem agente pode estudar e experimentar o aplicativo pronto; para construir sua própria versão, precisa de um ambiente com acesso aos arquivos.

## Reprodução local

```bash
python3 scripts/construir.py
node ~/.claude/skills/formato-curso-v6/scripts/auditar-curso.cjs curso.html --json verificacao/auditoria.json
node ~/.claude/skills/formato-curso-v6/scripts/testar-motor.cjs curso.html
node scripts/verificar.cjs
```

A montagem usa a skill v6 local e Python com Pillow. A verificação de navegador usa Playwright instalado neste ambiente. O site publicado funciona com arquivos estáticos, sem essas ferramentas de construção.

Fontes editáveis: `scripts/conteudo.py`, `scripts/conteudo2.py`, `scripts/conteudo3.py`. O construtor gera aulas, curso, landing, ilustrações vetoriais locais e kit. Não altera os assets do motor v6. Ilustrações criadas localmente por código, sem serviços de geração ou créditos. Telas de conversa são exemplos didáticos, não respostas capturadas de um modelo. A entrevista fornecida pelo usuário orientou os temas; não foram adotadas suas promessas de produtividade ou segurança.

Relatórios em `verificacao/` e `context/`. Revisão simulada não equivale a teste com pessoas reais.

## Publicação

Repositório público: https://github.com/linnoff88-dev/arckhe-da-ideia-ao-app-v6

Curso: https://linnoff88-dev.github.io/arckhe-da-ideia-ao-app-v6/

GitHub Pages publica a raiz de `main`. O curso integra o catálogo e o feed de cursos do portal, buscas e PRO.

## Mais no ARCKHÉ AI

Ficha do curso: https://linnoff88-dev.github.io/arckhe-da-ideia-ao-app-v6/cursos/318-da-ideia-ao-app-v6-desenvolva-com-ia-passo-a-passo/

Guia: https://linnoff88-dev.github.io/arckhe-da-ideia-ao-app-v6/aprender-inteligencia-artificial/

Catálogo: https://linnoff88-dev.github.io/arckhe-da-ideia-ao-app-v6/cursos/
