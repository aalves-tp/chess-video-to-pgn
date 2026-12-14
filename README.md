# Chess Video to PGN

In-browser app that converts a screen recording of an online chess game (standard start position) into a PGN file. No server and no upload.

How it works: samples the video, finds which squares changed once the board settles, and picks the legal move (chess.js) that best matches. No piece recognition.

Limitations: fixed board position, promotions are always queen, result is only detected for checkmate/draws.
