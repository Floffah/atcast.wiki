The upload form has a hard limit of 20MB.

## Online

If you aren't as technically inclined - go to the [FFMPEG online](https://ffmpeg-online.vercel.app/?inputOptions=-i&output=episode.opus&outputOptions=-ar%2048000%20-b%3Aa%2032000%20-ac%202) page

Here, all of the correct options are already set for you - just upload the file and click the 'Run' button.

## Command line

1. Make sure you have FFMPEG installed - https://www.ffmpeg.org/download.html
  - For MacOS/Linux users, you can just run `brew install ffmpeg`
2. Locate the file in your command line
3. Run `ffmpeg -i input.mp3 -ar 48000 -b:a 32000 -ac 2 episode.opus`


