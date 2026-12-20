# Folhas de medida do Seu Zé

Página pública das folhas de medida dos vídeos longos do Seu Zé pedreiro, publicada pelo GitHub Pages em https://seuzepedreiro.github.io/, a partir do repositório `seuzepedreiro/seuzepedreiro.github.io`.

O PDF e a capa ficam em `arquivos/` codificados em base64, porque o conector do GitHub só envia texto UTF-8. O workflow em `.github/workflows/pages.yml` decodifica os dois na publicação, então o visitante baixa o PDF normal, com endereço direto.

Pra atualizar uma folha, troque o arquivo `.b64` correspondente e faça push na `main`. A página republica sozinha.
