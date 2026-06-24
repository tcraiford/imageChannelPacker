# imageChannelPacker
Creates a blank png at a user-given resolution and packages grayscale images into each of the channels (RGBA) of the blank image to reduce number of texture calls performed by RT renderers who can then pull that data from each channel individually
