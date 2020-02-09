## Algorithm

LSB steganography works by encoding a secret message into the least-significant bit of each pixel in an image. In order to do this we need to do several things.

1. Use PIL to get details about the carrier image including file type, format details, and image size.
2. Read a payload message or file and and add buffers and any other details required to reconstruct the message later. Optionally you could also encrypt the payload message before hiding.
3. Determine if the carrier image is large enough to hide the payload message.
4. Convert the payload and buffers into binary data.
5. If the carrier image is large enough, iterate over all pixels in the carrier image and the payload message and alter the least-significant bit in each pixel to be the corresponding bit from the message. Record these new pixel values as a new image.
6. If the alterations are successful, save the new image.





