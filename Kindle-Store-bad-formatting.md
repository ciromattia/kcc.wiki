# Kindle Store Bad Formatting Examples

by: Alex Xu

Here are some formatting issues I've observed in some Kindle Store manga. Photos are of an eink Kindle, but similar issues exist on the Kindle apps for desktop and mobile. 

(Files generated with Kindle Comic Converter **do not** have these issues.)

If you want to leave a comment: https://github.com/ciromattia/kcc/discussions/1033

## Faded Black Levels

This causes unneccessarily low contrast, which is hard to see and can cause eyestrain.

![IMG_1507-0001](https://github.com/user-attachments/assets/3fd06257-f415-488e-b639-a619189caa4d)


This is comparing the Kindle Store version of 
Fire Force Vol. 1 on a Kindle Scribe 
against the Humble Bundle version on a Hisense A9.
Both devices are using Eink Carta 1200 panels.

The Kindle Scribe is completely capable of showing correct black levels,
demonstrated here with the Humble Bundle version:

![IMG_1507-0002](https://github.com/user-attachments/assets/64823c30-dbd6-44b9-80bb-d0993a90928d)

Incorrect black levels causes manga to look faded and washed out, and is a lot harder to see and can cause eyestrain.
E-ink is already lower contrast than LCD, there's no need to make the contrast even lower with non-black images in manga.

One more comparison (the Kindle store is clearly faded with added margins):

![Image](https://github.com/user-attachments/assets/88afabb7-459d-4d4a-8db0-c3d9ea4c515e)


## Unneccesary margins

Several manga like Blue Lock have margins added at the bottom.

![IMG_1507-0009](https://github.com/user-attachments/assets/97316ea4-0f2e-403c-88c8-1671b201b79e)

Manga should be fullscreen, since most Kindles are much smaller than physical paper volumes.
I've even seen cases where margins are added on all 4 sides, not just the bottom:

![IMG_1507-0011](https://github.com/user-attachments/assets/d1124d41-a3a5-4533-a251-41ec63b05fcf)

And yes, the margins are visible on Kindle for PC too (just at the bottom):

![Screenshot 2025-06-10 at 8 37 48 AM](https://github.com/user-attachments/assets/b71c4a54-aa04-420e-8ce1-028e5ddd611e)




(at the bottom and top:)

![image](https://github.com/user-attachments/assets/39e64cb5-959c-4530-b9a8-fe8058b17f58)





## Inferior image quality

Here are some comparisons between manga that 

1) **is not** rendered at my Kindle’s native resolution 
and 
2) **is** rendered at the native resolution of my Kindle. 


(Any blur you see is just how the image looks, images are in focus.)

![Untitled (27)](https://github.com/user-attachments/assets/266922c2-807a-4e02-9ee3-051a5604df2c)


![Untitled (12)](https://github.com/user-attachments/assets/5eb5e7b1-6476-458b-b61c-a1317dc423d0)

![IMG_1590](https://github.com/user-attachments/assets/e2f1c624-c240-4d62-bf43-468ca6c77ff4)


![IMG_1525 2](https://github.com/user-attachments/assets/0fe4ff25-dbd4-46b4-ad66-1de0dd0fb479)

![IMG_1521 2](https://github.com/user-attachments/assets/83f49c3c-f322-47b5-a087-9a3bf85044cc)


The manga that was rendered at my Kindle's native resolution from Kindle Comic Converter is strikingly clear.
By comparison, the other looks out of focus and blurry.

The main issue is that most manga on the Kindle Store is created with either KindleGen or Kindle Create with default settings.
In practice, this usually means a fixed resolution of x1920 or x2250 pixels in height.


KCC instead resizes directly to a kindle’s specific screen resolution, skipping that intermediate x1920 or x2250 step. 
This gives far better results with far fewer resizing artifacts and moire.
Moire can be a big problem due to the screen tones all manga use.

It is also the only way to utilize the full x2480 resolution of the Kindle Scribe. 


Moreover, the downscaler on Kindle is very blurry, KCC uses a much sharper LANCOZ downscaler.

KCC also uses technologies like MozJpeg to offer very efficient compression 
with minimal artifacting around the text, 
which can be very noticeable around page refreshes.
I've noticed Kindle Store manga having very heavy jpg compression artifacts, especially around text.

PNG and GIF can offer much better compression for monochrome manga images than JPG, but the PNG/GIF renderer on Kindle is [rather buggy](https://github.com/ciromattia/kcc/issues/665):

## gaps between spreads

![IMG_1507-0010](https://github.com/user-attachments/assets/945ae008-e894-48fe-b881-35199c098e9b)

## Incorrect page turn direction for right to left manga.

![IMG_1507-0007](https://github.com/user-attachments/assets/1c5e7245-c743-48e9-9e2c-26200f4ebf3b)

## Screentones don't pop

The screen tones look very faded on the Kindle Store compared to KCC:

![Screenshot 2025-06-10 at 8 59 01 AM](https://github.com/user-attachments/assets/31ed8d42-7f67-4fa0-a6f6-f1eaf9fc42a4)

Here's what the print edition looks like:

![IMG_1854 2](https://github.com/user-attachments/assets/d8fd9239-c403-4854-953d-c1529be221dc)




## 2 page spread alignment off by 1

Sometimes there's a single page misaligned in landscape:

![IMG_1507-0005](https://github.com/user-attachments/assets/6d1f35fb-9e09-4dea-89ca-6fce9a514b79)

which throws off the alignment off all further pages. The spine should have whitespace in the center, not on the edge.:


![IMG_1507-0006](https://github.com/user-attachments/assets/0bdcd391-7928-4725-bb2d-6145ba8da9f4)

## Conclusion

Kindle Store manga can have very bad formatting that can be fixed with Kindle Comic Converter

If you want to leave a comment: https://github.com/ciromattia/kcc/discussions/1033

## Source

https://youtu.be/ueDjSp64MrQ?si=7rH4IO7MsiFlpE55

https://drive.google.com/drive/folders/1MdzT-BNGQnecoVC6rKZUXs5ycHvaNX5R?usp=share_link

https://youtu.be/iSS9KN97qvo

https://youtu.be/mPJ4CBauJ68

https://www.youtube.com/watch?v=Mt9hAFjC_uc

https://www.youtube.com/watch?v=Hp1wCoosN6I
