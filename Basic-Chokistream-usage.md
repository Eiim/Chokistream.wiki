You'll need Java 17 or newer installed to launch Chokistream. I recommend downloading Java from [Adoptium](https://adoptium.net/) (the JRE versions are sufficient, JDK versions include the JRE and therefore also work). If you're using Linux, your distro's package manager likely has packages for Java 17.

When you first launch Chokistream, you'll see a screen like this:

![image](https://github.com/Eiim/Chokistream/assets/24627058/20f61a53-e626-412c-beb2-3e3f64fb1237)

You'll need to select the mod you're using and fill in the IP of your DS. These are the most important parts of the setup. There are a number of homebrew apps that can show you your IP, such as [FBI](https://db.universal-team.net/3ds/fbi) (Remote Install -> Recieve URLs over the network), [Wi-Fi Status Checker](https://db.universal-team.net/3ds/wifi-status-checker) and [ftpd](https://db.universal-team.net/3ds/ftpd) (both on Universal Updater). You could also use a network scanner, such as the one in the [WIFIman app](https://play.google.com/store/apps/details?id=com.ubnt.usurvey) or a PC utility like Nmap. You may want to set the layout for a better appearance, and the scale if you find that the image is too small. I recommend sticking to integer scaling, but decimal is also supported. Depending on your mod, you'll likely also want to set mod settings:

## NTR

![image](https://github.com/Eiim/Chokistream/assets/24627058/42a5d53a-0b13-4258-ac62-6a30d51c3a27)

Quality is a trade-off between image quality and speed. It ranges from 0-100. If the game you're streaming uses the bottom screen heavily, you may want to switch the priority screen to bottom, or adjust the priority factor. See the options page for more information.

## HzMod

![image](https://github.com/Eiim/Chokistream/assets/24627058/be9a6919-e1d7-4c36-9100-aee343f389a4)

Quality is a trade-off between image quality and speed. It ranges from 1-100. For versions supporting TGA, 0 quality requests TGA. (You can also use the check box).

## ChirunoMod

![image](https://github.com/Eiim/Chokistream/assets/24627058/cd98a4c7-19e8-4604-8c97-7260e448be67)

Quality is a trade-off between image quality and speed. It ranges from 1-100. You can also select the checkbox for TGA (lossless quality). Depending on your game, choose which screen (or both) to stream.

## Streaming

Once you're ready, hit "Connect!". After it connects to the 3DS, it should start showing the display(s). You can press `S` to take a screenshot, or up and down to adjust the quality if you're using HzMod or ChirunoMod. Press backspace to disconnect and return to the menu.