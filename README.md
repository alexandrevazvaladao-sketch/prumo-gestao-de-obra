# Prumo - Gestao de Obra

PWA offline de campo para o analista ou observador de obra acompanhar o avanco fisico de empreendimentos residenciais, sem depender de planilhas soltas.

## A ideia

Quem acompanha uma obra no dia a dia precisa registrar o que viu, cruzar com o planejado e ter isso a mao no celular, muitas vezes sem sinal. O Prumo junta tudo em um unico app instalavel.

**Diario e visitas:** observacoes, impressao (boa, regular, ruim) e fotos por etapa.

**Mapa de avanco:** por bloco e apartamento, com toque direto para marcar o que foi concluido.

**Equipes:** acompanhamento de equipamentos e mao de obra.

**Orcamento e cronograma:** cruzamento do avanco com o planejado, por macroservico, para apoiar a medicao.

**Offline:** funciona sem internet (service worker) e sincroniza entre aparelhos quando ha conexao.

**Acesso:** papeis de dono, administrador, editor e visualizador.

## Como e feito

Um unico index.html em HTML, CSS e JavaScript puros, sem etapa de build. Firebase (Auth e Firestore) para sincronizacao, com regras de acesso por papel. Construido de forma iterativa com Claude Code por um analista de obras de Goiania/GO.

## Dados

Este repositorio nao contem dados de nenhuma obra real: orcamento, cronograma e plantas ficam fora do codigo.

## Licenca

MIT.
