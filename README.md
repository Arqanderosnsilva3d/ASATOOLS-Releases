# ASATOOLS — Distribuição

Canal de distribuição das ferramentas do escritório **ASA Arquitetura** para o Autodesk Revit.

Este repositório contém **apenas o manifesto de versão e os instaladores publicados**.
O código-fonte é privado.

## Instalação

Baixe o instalador mais recente em **[Releases](../../releases/latest)** e execute.

O instalador permite escolher quais componentes instalar:

| Componente | O que é |
|---|---|
| **ASATOOLS** | Ferramentas de automação e o servidor MCP para Revit |
| **GRIFO** | Cotas automáticas, revestimento e documentação |

## Requisitos

- Windows 10 ou 11
- Autodesk Revit 2025 ou 2026
- Conexão com a internet e credencial de acesso (as ferramentas são de uso interno)

## Sobre os avisos do Windows e do Revit

Os componentes são assinados com o certificado do escritório. Na primeira instalação:

- O **Windows** pode mostrar "O Windows protegeu o computador" — escolha *Mais informações* e
  *Executar assim mesmo*.
- O **Revit** pode perguntar sobre um complemento não certificado — escolha **Sempre carregar**.

Depois dessa primeira vez, as atualizações não repetem as perguntas, porque a confiança fica
gravada pelo autor da assinatura e não pelo arquivo.

## Atualizações

O instalador verifica se há versão nova, avisa e **pergunta antes de instalar**. Ele nunca fecha
o Revit sozinho: se houver atualização, ela é aplicada e você recebe o aviso para fechar e
reabrir o Revit quando for conveniente — para não perder projeto não salvo.

## Histórico

As versões anteriores continuam disponíveis em Releases e não são removidas.
