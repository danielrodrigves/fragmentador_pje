# fragmentador_pje
O Fragmentador de Autos do PJe (Processo Judicial Eletrônico) subdivide PDFs completos baixados do PJe em arquivos individuais por ID e permite selecionar peças específicas para uma subpasta selecionados/. Todo o processamento ocorre localmente no seu navegador, sem envio de arquivos para a internet/. Otimizado para o PJe da Justiça Eleitoral.
Fragmentador de Autos do PJe (Processo Judicial Eletrônico)
=======================================================

Aplicação web portátil, 100% local e offline, desenvolvida para subdividir
arquivos PDF completos baixados do PJe em arquivos individuais por ID e
facilitar a seleção cumulativa de peças para uma subpasta "selecionados/".

Otimizado para o uso no PJe - Processo Judicial Eletrônico - da Justiça
Eleitoral.

Em desenvolvimento (versão open beta). Caso apresente inconsistências, favor relatar ao desenvolvedor.


PRINCIPAIS FUNCIONALIDADES
--------------------------

1. Divisão automática por ID (Aba 1)
   - Identifica a capa/índice inicial e a salva como:
     <processo> - S00001 - Índice.pdf
   - Separa cada peça em ordem cronológica pelo carimbo do PJe:
     <processo> - S00002 - ID <numero> (Tipo - Descrição - DD_MM_AAAA).pdf
   - Limita o conteúdo entre parênteses a 80 caracteres para evitar erros de
     caminho longo no Windows e no OneDrive.
   - Permite pré-visualizar, filtrar e selecionar IDs antes de salvar, ou
     dividir e salvar o processo inteiro diretamente.

2. Seleção de IDs em pasta já dividida (Aba 2)
   - Abre uma pasta *_dividido já existente.
   - Permite colar listas de números de IDs (separados por espaço, vírgula,
     ponto e vírgula ou quebra de linha) e/ou marcar peças manualmente.
   - Conta com botão-filtro para exibir apenas os arquivos selecionados.
   - Copia os arquivos escolhidos para a subpasta "selecionados/" sem mover
     nem apagar os originais, podendo ser repetido quantas vezes quiser.

3. Privacidade e funcionamento offline
   - Todo o processamento é feito localmente no navegador (HTML/JavaScript),
     sem envio de documentos para servidores externos.
   - Possui Modo Claro e Modo Escuro (Dark Mode).


COMO USAR
---------

Opção A — Uso local (arquivo único portátil):
  1. Baixe o arquivo "FatiadorPJe_Portatil.html".
  2. Abra-o diretamente em um navegador moderno (Google Chrome ou Microsoft
     Edge recomendados para gravação direta em pastas no disco).
  3. Ao escolher a pasta de saída no navegador, selecione uma subpasta
     dedicada (ex.: Documentos/PJe_Saida). Caso prefira, utilize a opção
     de download em arquivo .ZIP.

Opção B — Uso pelo navegador (GitHub Pages):
  Acesse: https://danielrodrigves.github.io/fatiador_pje/
  (Mesmo acessado pela web, os PDFs continuam sendo processados 100% no
  seu próprio computador, sem upload.)


BIBLIOTECAS DE TERCEIROS UTILIZADAS
-----------------------------------

- PDF.js (Apache-2.0)
- pdf-lib (MIT)
- JSZip (MIT / GPLv3)


AUTORIA E LICENÇA
-----------------

Aplicação desenvolvida por Daniel O. Rodrigues (Natal, RN, Brasil).
GitHub: https://github.com/danielrodrigves/fragmentador_pje

Obs.: Este projeto foi desenvolvido com o auxílio de IA.
Distribuído sob a licença MIT. Consulte o arquivo LICENSE para mais detalhes.
