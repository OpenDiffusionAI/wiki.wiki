My intention is that this page eventually become a grid of Tuning vs speed, for the current standard 4090 card.

FOr now heres just a quick snapshot:

using OneTrainer with LION, batch size 8, bf16 finetune of sdxl, on a 4090, with gradient saving, xformers, and no EMA.
the batch 8 gives me an effective speed of 4 it/s (which is actually 1 batch every 2 seconds)
So doing one epoch of a 20k image set takes around 80 minutes.
