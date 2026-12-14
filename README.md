# Famílias Arisianas

Este site funciona em um único arquivo HTML, sem dependências externas. Abra index.html no navegador ou publique os arquivos desta pasta na raiz do GitHub Pages. Selecione a branch e a pasta de publicação em Settings → Pages. A versão pública inicia sem dados pessoais. Se o mesmo navegador já tiver um cadastro da antiga versão Raízes nesse endereço, ele pode ser recuperado na primeira abertura.

## Pessoas e árvores

1. Em Pessoas, escolha Cadastrar. Deixe todas as famílias desmarcadas para manter uma pessoa independente.
2. Em Famílias, escolha Nova família. Abra a árvore e use Incluir pessoa para escolher um ou mais cadastros ou criar uma ficha.
3. Abra a ficha para editar as famílias e o parentesco exibido em cada uma. O texto é um rótulo. Para desenhar a filiação escolha os genitores em Editar ficha. Os genitores podem estar fora da árvore. A mesma foto, nome, história e relações são usados em todas as famílias.
4. As fotos podem ser trocadas ou removidas na ficha. Use Listar membros para filtrar o cadastro pela família atual.
5. Arraste a árvore ou use as setas. A moldura enquadra todos os membros. Gerar imagem exporta a árvore ativa em PNG, com uma opção mais leve.

Retirar a marca de uma família mantém a pessoa no cadastro global. Excluir uma árvore mantém os cadastros pessoais. Excluir uma pessoa remove o cadastro e os vínculos em todas as árvores.

## Avisos

Um genitor de fora é uma situação possível. Em Avisos, confira a ficha e escolha se deve incluir o genitor, revisar o vínculo ou deixá-lo externo. A imagem da árvore só desenha os membros dessa árvore. Os avisos também cobrem anos de nascimento incompatíveis e rótulos de filho ou filha sem genitor vinculado. O sistema impede ciclos de filiação, pais repetidos e mais de dois genitores por pessoa. Há um vínculo de cônjuge por pessoa. Esses limites são do modelo atual.

## Importação por texto

    # FAMÍLIA 🌳
    Silva
    # Patriarca / Matriarca
    Pedro Silva (Patriarca) 💍 Ana Costa
    # Pais
    Jorge Silva (Pai Pedro) ☠️
    # Filhos
    Lia Silva (Filha Adotiva Pedro) ❓

Use o primeiro nome único ou o nome completo. Confira as coincidências de nomes antes de importar. Reutilizar uma ficha preserva o cadastro e acrescenta os novos vínculos. Para homônimos, crie fichas separadas. Importar uma árvore de nome existente atualiza a participação de seus membros. Os dados compartilhados não são apagados. O texto original não reflete alterações feitas manualmente depois.

## Armazenamento

Dados e fotos ficam no navegador, usando IndexedDB e armazenamento local como alternativa. Não há contas, servidor ou sincronização entre dispositivos. Duas abas abertas ao mesmo tempo podem sobrescrever alterações. Guarde backups antes de atualizar, limpar o navegador ou mudar de endereço. O menu de três pontos salva todas as famílias, fotos e pessoas sem família em JSON. Restaurar um backup completo substitui todo o cadastro. O JSON antigo de árvore individual abre a revisão de importação de uma família.

Mantenha os backups e a versão pessoal com dados reais fora de repositórios públicos. O arquivo JSON não é criptografado.

Fonte Pixelify Sans com licença SIL Open Font License no arquivo OFL.txt.
