# CelGrade LM — Downloads oficiais

<p align="center">
  <img src="https://raw.githubusercontent.com/LuuizV/CelGrade-LM/main/web/brand-original.png" alt="Identidade visual do CelGrade LM" width="360">
</p>

<p align="center"><strong>Menos conflitos. Mais possibilidades.</strong></p>
<p align="center">Instaladores e atualizações oficiais do CelGrade LM para Windows x64.</p>

<p align="center">
  <a href="https://github.com/LuuizV/CelGrade-LM-Releases/releases/latest"><img src="https://img.shields.io/github/v/release/LuuizV/CelGrade-LM-Releases?label=%C3%BAltima%20vers%C3%A3o" alt="Última versão publicada"></a>
  <a href="https://github.com/LuuizV/CelGrade-LM"><img src="https://img.shields.io/badge/c%C3%B3digo--fonte-CelGrade--LM-135F49" alt="Repositório de código-fonte"></a>
</p>

## Baixar o aplicativo

**[Acessar a última versão estável](https://github.com/LuuizV/CelGrade-LM-Releases/releases/latest)**

1. Abra o link acima e encontre a seção **Assets**.
2. Baixe o arquivo `CelGrade-LM-Setup-<versão>.exe`.
3. Execute o instalador no Windows x64 e abra o aplicativo pelo atalho criado.

Os arquivos `.blockmap` e `latest.yml` são metadados utilizados pelo atualizador. Para uma instalação manual, normalmente basta o instalador EXE. Não é necessário instalar Python, Node.js ou banco de dados separadamente.

> **Segurança:** o instalador ainda não possui assinatura digital Authenticode. O Windows pode indicar editor desconhecido. Confira a origem do arquivo e não desative as proteções do sistema.

## O que é o CelGrade LM?

O CelGrade LM é um aplicativo desktop para planejamento de horários acadêmicos, desenvolvido com Electron, TypeScript, SQLite e um solucionador CP-SAT (Google OR-Tools).

Entre suas funcionalidades estão a geração e comparação de alternativas de grade, os cadastros de professores, salas, disciplinas, turmas e ofertas, a gestão de horários matutinos e vespertinos, a divisão de práticas e rodízios, a análise de formandos, a edição manual com cadeados e avisos de conflitos e a exportação de horários em **PDF e Word (DOCX)**.

O planejamento é executado localmente, sem exigir conta online ou servidor remoto. O aplicativo auxilia a organização acadêmica; os resultados devem ser revisados pelo responsável.

## Versão de referência: 1.7.3

- Blocos teóricos da mesma oferta distribuídos em dias diferentes, preservando as regras próprias das práticas.
- Disponibilidade e conflitos de todos os docentes associados à oferta considerados na geração e na edição.
- Funcionalidades de práticas divididas, rodízios e exportações PDF e Word preservadas.

Consulte [todas as releases](https://github.com/LuuizV/CelGrade-LM-Releases/releases) para obter as notas da versão mais recente e as versões anteriores. O [código da versão 1.7.3](https://github.com/LuuizV/CelGrade-LM/tree/f71397bb54331c7809849409b513150185f5ade8) corresponde à revisão usada na publicação.

## Atualizações e preservação dos dados

O aplicativo pode consultar novas versões pelo GitHub. O download e a instalação dependem do consentimento do usuário. Antes da instalação pelo atualizador, é criado um backup JSON na pasta `backups-atualizacao`, no diretório local de dados.

O banco acadêmico permanece separado dos arquivos do programa. Recomenda-se exportar um backup JSON externo antes de atualizar, especialmente ao migrar de versões antigas.

**Vindo da versão portátil 0.3?** Exporte o backup na versão antiga, feche o aplicativo e instale a versão atual. Confira os cadastros e, caso necessário, restaure o backup em **Dados e backup**.

O planejamento permanece disponível offline; a verificação e o download de atualizações exigem internet.

## Suporte e documentação

- [Página principal e funcionalidades](https://github.com/LuuizV/CelGrade-LM)
- [Código da versão 1.7.3](https://github.com/LuuizV/CelGrade-LM/tree/f71397bb54331c7809849409b513150185f5ade8)
- [Histórico de mudanças](https://github.com/LuuizV/CelGrade-LM/blob/f71397bb54331c7809849409b513150185f5ade8/CHANGELOG.md)
- [Guia de uso](https://github.com/LuuizV/CelGrade-LM/blob/f71397bb54331c7809849409b513150185f5ade8/docs/GUIA-DE-USO.md) e [arquitetura](https://github.com/LuuizV/CelGrade-LM/blob/f71397bb54331c7809849409b513150185f5ade8/docs/ARQUITETURA.md) (documentação complementar de diferentes etapas do projeto).
- [Relatar erros ou sugerir melhorias](https://github.com/LuuizV/CelGrade-LM/issues)

**Privacidade:** não publique bancos SQLite, backups acadêmicos ou dados pessoais de estudantes e professores nas issues. Use dados fictícios para reproduzir problemas.

## Autoria

**Luiz Vicente Gomes Jirardi** e **Marcus Vinicius Magalhães França Filho**, estudantes de Ciência da Computação da Universidade Estadual do Sudoeste da Bahia (UESB). Projeto desenvolvido com o incentivo do professor **Roque Mendes Prado Trindade**, no âmbito da disciplina de Análise de Algoritmos.

Este repositório é dedicado à distribuição do aplicativo; o desenvolvimento está no [CelGrade-LM](https://github.com/LuuizV/CelGrade-LM).
