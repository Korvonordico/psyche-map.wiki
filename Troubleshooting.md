# Troubleshooting

**The page stays black or the map does not appear.**
The page needs internet: the 3D library comes from cdn.jsdelivr.net. Check your connection, then reload.

**No sound.**
The browser starts sound only after your first click on the page. Also check the two sound buttons at the top
right, next to Customize.

**I talked about a memory but it is not on the map.**
New memories arrive with the morning job, not right away. Run `python collegamento/psyche.py status` to see what is
waiting, or `python collegamento/psyche.py work` to run the job now. Then press the red "Update" button on the page:
until you press it, the news stays hidden.

**A memory was dropped.**
The text of every planet and moon must be copied from your own words: the program throws away anything that is not.

**Hermes messages do not reach the map.**
Install with `--hermes`, and on Hermes' first start answer yes when it asks you to allow the hook.

**I want to stop for a while.**
`python collegamento/psyche.py off` stops writing the diary; `on` starts it again. Your map stays as it is.

Still stuck? Open an [issue](https://github.com/Korvonordico/psyche-map/issues) and say what you did and what you
saw.
