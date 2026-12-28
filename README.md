# YouTube to MP3

A small Python script that downloads a YouTube video and saves its sound as an MP3.

## Run it

```bash
pip install -r requirements.txt
python main.py
```

1. Paste a link. It has to look like `https://www.youtube.com/watch?v=…`; short `youtu.be` links don't work.
2. Choose `highest` or `lowest` quality.
3. Find the MP3 in the `saved` folder. Type `q` to quit.

## Stack

Python, `pytube` for the download and `moviepy` for the conversion.

## If it fails

YouTube changes often, and `pytube` stops working until it's updated. Try `pip install --upgrade pytube` first.

Only download videos you have the right to use.
