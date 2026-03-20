# Player informations
- [FIDE API](https://github.com/cassiofb-dev/fide-api)
- [Deutscher Schachbund](https://www.schachbund.de/api.html) in the future if they provide an API with [nuLiga](https://dsb-schach.liga.nu/cgi-bin/WebObjects/nuLigaSCHACHDE.woa/wa/home)
# Game imports
- [Lichess API](https://lichess.org/api) with [Java Client](https://github.com/tors42/chariot)
- [Chess.com API](https://www.chess.com/news/view/published-data-api) with [Java Client](https://github.com/sornerol/chess-com-pubapi-java-wrapper)
# Game Analysis
- [ChessDB](https://www.chessdb.cn/cloudbookc_api_en.html)
- Stockfish Engine -> because of cost request are in order 
  1. Lichess (https://lichess.org/api/cloud-eval?fen=[FEN])
  2. ChessDB (https://www.chessdb.cn/cdb.php?action=queryall&board=[FEN])
  3. [Stockfish Online by Jacute Technologies](https://stockfish.online/)
  4. [RapidAPI](https://rapidapi.com/cinnamon17/api/chess-stockfish-16-api)