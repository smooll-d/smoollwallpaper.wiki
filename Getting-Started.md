This guide showcases how to get started using SmoollWallpaper (swall).

***

## Dependencies
Before we get started, we need to make sure that swall won't break on our first start. Below you will find a list of all the things you need to do before downloading swall.

- First of all you need to have Linux (obviously).
- This script only runs on Desktop Environments and Window Managers that have **X11** support. **NO WAYLAND!** Don't worry most DEs and WMs have X11. You're probably running it right now.
- [xwinwrap](https://github.com/ujjwal96/xwinwrap). [Here's](https://github.com/ujjwal96/xwinwrap#installing) how to install it.
- Python. It should be preinstalled on your system. **Python >=3.6 required!**
- mpv
- colorama. ```$ pip3 install colorama```
- xorg-xprop
- A way to unzip an archive.
- Knowledge of the terminal. (sorry if you don't like using or don't want to use the terminal. A graphical interface will come in the future)

For now that's all, but there will probably be more as the script grows.

***

## Actually getting started
Now that we have everything required for swall to run, we need to download swall itself. First we need to go to the releases page, so go back to the main page and on the right side of the page you will see a releases button.

![releases](https://user-images.githubusercontent.com/75096339/188282984-00cc08d3-1e8c-41c4-8a3e-7be12b57669d.png)

Click on the latest release and download the `SmoollWallpaper.zip` archive.

![archive](https://user-images.githubusercontent.com/75096339/188283070-7811c048-0246-470a-9358-5a7a16c3a425.png)

Next unzip the archive and (using the terminal) go into the SmoollWallpaper directory. There will be a lot of confusing file names but the only one you're looking for is the `swall_video.py` file.

You can run it by typing in the terminal either this:

```
$ chmod +x ./swall_video.py
$ ./swall_video.py
```

or:

```
$ python ./swall_video.py
```

Either way you do it, it will probably work (if you have all the dependencies). After running the script, you will see a message that looks similar to this:

<p align="center">
    <img src="https://user-images.githubusercontent.com/75096339/188284033-a134c74c-c01b-4aa4-b770-42e82a50b7a8.png" alt="path_message" />
</p>

That means the program is working as expected. But we need to do some more configuration to be able to animate our wallpaper. If you look at the message again, you will see a path to a file in your `.config` folder. That's the swall configuration file in which you will specify the path to your wallpaper file (and other not as important settings). So open this file in your favorite text editor and edit the `Path` option to point it to your wallpaper file (video only. I know it's weird but normal wallpapers will be available in the future).

Now if you save the file and run the program again you should see a terminal output similar to this:

<p align="center">
    <img src="https://user-images.githubusercontent.com/75096339/188284082-4ae76d4e-e7dc-431b-8151-602b67797d5a.png" alt="script_running" />
</p>

**Note: You need to click on your desktop or minimize the terminal and wait a couple of seconds so xwinwrap and mpv can load.**

That means the program is running and your wallpaper is showing on your desktop. The script was designed to pause when the desktop is not in focus which means that if you focus on your terminal (or any app) the wallpaper will stop. In the future you will be able to specify a command flag or check an option in the config file so the wallpaper doesn't stop but for now you need to live with it.

And that's it! The wallpaper is running! (unless there were some errors that showed up on the way. Please make an issue so we can help you in fixing the problems)

***

## Stopping the script

If you'd like to stop swall:
- press Ctrl+C
- focus on your desktop
- focus on your terminal and keep pressing Ctrl+C until there's a `KeyboardInterrupt` error.