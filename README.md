# Estetica - Gestao Automotiva

Sistema desktop Windows para gestao de oficina automotiva (funilaria, estetica e mecanica), com ordens de servico (OS), financeiro, relatorios, impressao de formularios e envio via WhatsApp.

## Sobre este repositorio

Este repositorio (`Estetica-System`) e usado como canal de distribuicao de versoes para clientes:

- Publicacao de `releases` oficiais.
- Distribuicao do instalador `Setup-Estetica.exe`.
- Base para o modulo de atualizacao automatica da aplicacao.

Codigo-fonte principal:

- https://github.com/andreypiekas/Estetica

## Download

Baixar a versao mais recente:

- https://github.com/andreypiekas/Estetica-System/releases/latest/download/Setup-Estetica.exe

Lista de releases:

- https://github.com/andreypiekas/Estetica-System/releases

## Funcionalidades da aplicacao

- Dashboard com indicadores operacionais e financeiros.
- Cadastro de clientes, veiculos, servicos e status de OS.
- Fluxo completo de ordem de servico com checklist, itens, totais e historico.
- Financeiro com contas a receber, contas a pagar e caixa.
- Exportacao de OS em PDF e XLSX.
- Impressao de checklist, orcamento de funilaria e orcamento de estetica.
- Envio de resumo para WhatsApp.
- Licenciamento offline por HWID com assinatura RSA (`.pem` + token/arquivo `.lic`).
- Atualizacao automatica por GitHub Releases.

## Instalacao

1. Baixe `Setup-Estetica.exe` na release mais recente.
2. Execute o instalador como administrador.
3. Abra o sistema e ative a licenca em `Configuracoes > Licenca`.

## Atualizacao automatica

A aplicacao pode verificar atualizacoes ao iniciar:

1. Consulta a release mais recente neste repositorio.
2. Se houver nova versao, pergunta se deseja baixar.
3. Apos o download, pergunta se deseja instalar.
4. Fecha o app, executa o instalador e reabre o sistema (opcional).

## Licenciamento

- O sistema usa licenca assinada localmente (`payload.assinatura`).
- A assinatura e validada com `license_public.pem`.
- Sem licenca valida, o sistema fica bloqueado, liberando apenas configuracoes para ativacao.

## Suporte e contato

Responsavel:

- Andrey Gheno Piekas
- +55 49 98432-9374
- estetica@piekas.com

## Observacao

Este repositorio foca na distribuicao de versoes. Para desenvolvimento, arquitetura e contribuicao, use o repositorio principal:

- https://github.com/andreypiekas/Estetica
