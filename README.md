# Famílias Arisianas

Este site funciona em um único arquivo HTML, sem dependências externas. Abra index.html no navegador ou publique os arquivos desta pasta na raiz do GitHub Pages. Selecione a branch e a pasta de publicação em Settings → Pages. A versão pública inicia sem dados pessoais. Se o mesmo navegador já tiver um cadastro da antiga versão Raízes nesse endereço, ele pode ser recuperado na primeira abertura.

## Pessoas e árvores

1. Em Pessoas, escolha Cadastrar. Deixe todas as famílias desmarcadas para manter uma pessoa independente.
2. Em Famílias, escolha Nova família. Abra a árvore e use Incluir pessoa para escolher um ou mais cadastros ou criar uma ficha.
3. Abra a ficha para editar as famílias e o parentesco exibido em cada uma. O sistema identifica o genitor pelo texto quando a filiação está vazia. Você também pode selecionar um ou dois genitores em **Editar ficha**. Os genitores podem estar fora da árvore. A mesma foto, nome, história e relações são usados em todas as famílias.
4. As fotos podem ser trocadas ou removidas na ficha. Use Listar membros para filtrar o cadastro pela família atual.
5. Arraste a árvore ou use as setas. A moldura enquadra todos os membros. Gerar imagem exporta a árvore ativa em PNG, com uma opção mais leve.

Retirar a marca de uma família mantém a pessoa no cadastro global. Excluir uma árvore mantém os cadastros pessoais. Excluir uma pessoa remove o cadastro e os vínculos em todas as árvores.

## Árvore geral de Arísia

Abra **Geral** para ver todas as pessoas deste navegador, inclusive quem ainda não pertence a uma família. Cada ficha aparece uma vez. Os cartões mostram as famílias da pessoa. Use **Localizar** para buscar por nome ou família, a moldura para ver a árvore inteira e **Gerar imagem** para baixar o PNG completo ou leve. Na ficha, **Ver em Arísia** centraliza a pessoa na visão geral.

### Identificação automática

Um único genitor basta para ligar o filho à árvore. Por exemplo, em “Filha de Ana / Neta de Jorge”, o sistema procura Ana no cadastro e mantém a informação sobre o avô no cartão. Para ligar Ana a Jorge, informe essa filiação na ficha dela, se for o caso. Também são aceitos “Filho Pedro”, “Filha adotiva da Ana” e variações de maiúsculas e acentos.

A identificação vale para fichas antigas ao abrir o site, cadastros novos e importações. A leitura não grava alterações no navegador até o próximo salvamento. Se houver mais de uma correspondência, a identificação prioriza a família da ficha. Se ainda houver dúvida, use o nome completo ou selecione o genitor na ficha. Vínculos manuais têm prioridade. Desmarque **Identificar pelo parentesco** para escolher os genitores manualmente ou deixar a filiação em branco.

### Pais de famílias diferentes

Quando há apenas um genitor e ele pertence a outra família, a árvore do filho o exibe com uma borda azul-clara. Quando há dois genitores e cada um já participa diretamente de uma família, ambos aparecem nas árvores um do outro. A borda azul-clara indica a participação automática por filiação. Essa participação não cria uma ficha, não pressupõe casamento e não altera as famílias escolhidas para o filho. Se o vínculo deixar de existir, as participações manuais continuam valendo. Para manter alguém em várias árvores, use **Editar famílias** na ficha.

### Nomes repetidos

Na importação de texto, o site reúne linhas com o mesmo nome completo, ignorando diferenças de maiúsculas, acentos e espaços. Se uma pessoa aparece como matriarca e mãe, o cartão mantém os dois papéis e a árvore liga a mãe aos filhos. Confira o total em **Conferir**. Desmarque **Reunir nomes completos repetidos** se a lista contiver homônimos.

Em cadastros antigos, fichas compatíveis com o mesmo nome completo na mesma família aparecem em um cartão. Os registros originais ficam separados até você confirmar a união. Abra **Pessoas → Nomes repetidos** ou toque em **Comparar fichas** no cartão. Use **São pessoas diferentes** para separar homônimos ou **Unir fichas** para reunir vínculos e anotações em todas as árvores. Guarde um backup antes de confirmar. Ao reimportar uma árvore, verifique também as uniões indicadas na confirmação.

Quando há dados conflitantes, como fotos diferentes ou anos de nascimento diferentes, o site mantém as fichas separadas para revisão. Ao cadastrar manualmente um nome já conhecido, confira se quer aproveitar a ficha existente ou criar uma pessoa diferente.

## Avisos

Um genitor de fora é uma situação possível. Em Avisos, confira a ficha e escolha se deve incluir o genitor, revisar o vínculo ou deixá-lo externo. A imagem da árvore inclui também os vínculos exibidos por filiação. Os avisos também cobrem anos de nascimento incompatíveis e rótulos de filho ou filha sem genitor vinculado. O sistema impede ciclos de filiação, pais repetidos e mais de dois genitores por pessoa. Há um vínculo de cônjuge por pessoa. Esses limites são do modelo atual.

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

Dados e fotos ficam no navegador, usando IndexedDB e armazenamento local como alternativa. Não há contas, servidor ou sincronização entre dispositivos. Se o cadastro mudar em outra aba, recarregue a página antes de editar. Guarde backups antes de atualizar, limpar o navegador ou mudar de endereço. O menu de três pontos salva todas as famílias, fotos e pessoas sem família em JSON. Restaurar um backup completo substitui todo o cadastro. O JSON antigo de árvore individual abre a revisão de importação de uma família.

Para atualizar, continue usando o mesmo endereço, navegador e perfil. Evite limpar os dados do site. Na primeira gravação com pessoas já cadastradas, esta versão guarda uma cópia do cadastro anterior no navegador. Para baixá-la, acesse **⋯ → Baixar cópia anterior**. Para salvar o estado atual fora do navegador, use **⋯ → Backup completo (JSON)**.

Mantenha os backups e a versão pessoal com dados reais fora de repositórios públicos. O arquivo JSON não é criptografado.

Fonte Pixelify Sans com licença SIL Open Font License no arquivo OFL.txt.
