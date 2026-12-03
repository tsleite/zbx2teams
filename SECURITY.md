# Segurança

## Como relatar uma falha

Achou uma vulnerabilidade no zbx2teams? Use o **reporte privado** do GitHub: [Report a vulnerability](https://github.com/tsleite/zbx2teams/security/advisories/new). Se preferir, escreva para **tsleite26@proton.me** com o assunto "Segurança zbx2teams".

- **Não abra uma issue pública** com os detalhes antes da correção.
- Conte a versão do Zabbix, o passo a passo para reproduzir e o impacto que você enxerga.
- Não inclua URLs de webhook, tokens, senhas ou dados reais de servidores. Use dados de teste.

A resposta inicial vem em até 7 dias. A correção sai no próprio repositório e o relato é creditado, se você quiser.

## Versões cobertas

Só a versão mais recente do branch `main` recebe correções.

## Boas práticas ao usar

- **Trate a URL do Workflow do Teams como senha.** Quem tiver essa URL consegue postar no canal. Guarde-a só no campo *Send to* da mídia do usuário e nunca em arquivos versionados.
- Se a URL vazar, apague o Workflow no Teams e crie outro.
- O parâmetro `http_proxy` vem vazio. Preencha só no seu Zabbix, sem publicar o endereço do proxy.
- Nos prints que compartilhar, oculte nomes de host, IPs e nomes de pessoas.
