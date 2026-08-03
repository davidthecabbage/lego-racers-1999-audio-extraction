I haven't seen any public record of a way to get Lego Racers' rather unique sound effect files, so I figured I'd do it myself and share it here! It was a grueling process of trial and error with many programs failing, but eventually success was had with converting this beautiful game's sound effects to WAV format.

This is all with Windows. Sorry if you're using a different OS, I did it in windows 10/11.





0: Make a folder to contain all of this mess. It will get messy.

1: Get the Lego Racers 1999 iso:

<img width="966" height="322" alt="Step 1" src="https://github.com/user-attachments/assets/237e7feb-7e61-4ec3-a45c-9a0d05cf327b" />


2: Mount the iso, letting you see the FIRST level of files.

<img width="1292" height="1059" alt="Step 2" src="https://github.com/user-attachments/assets/5deac22a-2f68-4ab4-b4c8-7f6153f6cba5" />


3: Use Uniextract Tool:

<img width="349" height="198" alt="Step 3" src="https://github.com/user-attachments/assets/ac076c97-8f0b-4361-93dd-314cbbcd70de" />

This step was pretty specific. Have to select both a target that we're decrypting, and a place to put the decrypted files. For the "Archive/Installer to" section, have 'extract' selected, and navigate to the currently mounted lego racers 1 iso. Within that file, data1.cab is what we target. Next, specify a place for the converted files to go - tell "Destination directory" to put this converted decrypted data1.cab file somewhere you can keep track of it, likely your folder that contains the mess.

4: The data1.cab will have been extracted, and where you specified the decrypted folder will go, you will find a folder named "Program_Files_Group". Inside of this folder, there are a bunch of different file types like .tun, .dll, .avi, and .JAM. 

<img width="703" height="1075" alt="Step 4" src="https://github.com/user-attachments/assets/160479b7-5902-4dc3-9ed5-6129b0372896" />

If you are here, congrats! You're at the SECOND level towards getting these sound effects. What we're looking for within this Program_Files_Group is the LEGO.JAM file - this is the archive file with the sound effects in it.

5: Use the JAM extractor tool that Rock Raiders united graciously provided at: https://rockraidersunited.com/topic/2470-legojam-file-extractor/

<img width="1242" height="875" alt="Step 5 1" src="https://github.com/user-attachments/assets/f5e43f73-4fc9-4720-b310-8b91a80c2e45" />

This was a unique process. When you extract the tool from the zip folder it downloads in, you'll have a folder with a bunch of files inside of it, including a "JAMExtractor.exe" file:

<img width="798" height="638" alt="Step 5 2" src="https://github.com/user-attachments/assets/b03754a1-33c5-4664-958d-25171e64e7d7" />

Usually I'd assume that I just run a .exe file and go from there, but the creator of the jam extractor also let this program run if you just drag your LEGO.JAM file ONTO the JAMExtractor.exe application, without even running it. Literally dragging the LEGO.JAM file onto the icon of the .exe file. When I drag LEGO.JAM over the JAMExtractor.exe, a message opens up next to my mouse pointer that says "open with Lego Racers JAM extractor." I'm on win 11, but I think I remember doing this on win 10 before. I don't remember that message popping up next to my mouse on win 10. Whatever the case, dragging the JAM onto the exe is what worked for me. 

6: When the JAMExtractor works, it creates a copy of your JAM file, but now accessible via file explorer, inside of the file directory where the LEGO.JAM file came from - in my case, that's just the Program_Files_Group. This file is just named LEGO. And that means that we're in one layer deeper, the THIRD layer of decrypted files! 

<img width="642" height="954" alt="Step 6" src="https://github.com/user-attachments/assets/97118d50-dc6a-42a3-b22d-71fdb9c33563" />


7: Inside LEGO, you will find two more folders - GAMEDATA and MENUDATA.

<img width="670" height="303" alt="Step 7 1" src="https://github.com/user-attachments/assets/a765ddca-21bc-4030-85d9-f055681dbaca" />

Within each of these two folders are more folders - and within each of these various foulders are LOTS of different kinds of files. 

<img width="702" height="670" alt="Step 7 2" src="https://github.com/user-attachments/assets/751b26dc-e6b8-41ce-aad7-f2d81709ede2" />

The only ones that we're interested in are the files labeled as PCM files. This step can be a bit of work, but what I did (and what I suggest doing) was go into each and every one of these folders and collect all of the PCM files. I put each PCM file from each individual folder all into one big folder of PCM files. It helped to sort each of these folders by file type so that I could select all of the pcm files at once, instead of having to sort through meticulously:

<img width="641" height="927" alt="Step 7 3" src="https://github.com/user-attachments/assets/416c10db-ab8f-49ff-8189-3b82c61db30d" />

What I did whenever there was duplicate files inside this big folder is just skip or replace those files, I don't think it matters much. I could be wrong. In the end I had 643 PCM files. Woo wee!

<img width="3007" height="1335" alt="Step 7 4" src="https://github.com/user-attachments/assets/cf771c3c-0fcb-48d2-9378-315c1a184a8c" />


8: Once all the tedium of collecting these PCM files into one big folder has been done, it's time to convert them to wav files!
To do that, I used a command line program called SoX. I'm not super familiar with command line type things, so this was a little scary for me, but I did figure it out in the end! Much thanks to chatGPT, not sponsored.

I downloaded the program SoX, and I put the sox.exe into my folder with all the PCM files in it:
<img width="761" height="579" alt="Step 8 1" src="https://github.com/user-attachments/assets/1ab08b4e-aec2-479b-baca-32f896a894ac" />

Right click an empty space within this big folder of PCM files, and click "open in terminal". A CMD window (or windows powershell) should open up.

To make sure SoX is working, type "sox --version" into the terminal and press enter. If you see that the program returns to you what version SoX is, then you're in business! For me, it showed "SoX v14.4.2":

<img width="1117" height="631" alt="Step 8 2" src="https://github.com/user-attachments/assets/fb6b2189-6b3e-4ce4-88a4-c1261c976860" />

9: Running the converter from ADPCM to PCM:
This is where much of the challenge came into play for me. It took me a long time of trial and error to discover that these PCM files aren't actually PCM files, but are instead ADPCM files! That meant that I needed to use SoX, not something like ffmpeg. At least from what I got working. It also took a long time to figure out what Hz these files are supposed to be played at. I'll get into that later.

I wanted initially just to run the command to convert one ADPCM file into a WAV file. This test I did on DRAGON.PCM, and it used this command:

sox -t ima -r 11025 -e ima-adpcm "DRAGON.PCM" -e signed-integer -b 16 "DRAGON.wav"


After pressing enter with that command in Windows Powershell (the command line window), a file called DRAGON.wav shows up in the big folder of PCM files. If it sounds like what you would expect the dragon does in the Knightmare-Athon race, we're golden! 
Delete that WAV file now, just to get it out of the way - next we're going to convert each and every PCM file inside this folder with a batch process - that is, one command that will convert all 634 files, so you don't have to run a separate command for each file.

(Side note - I experimentally found 11025 to be the right-sounding Hz to convert these ADPCM files to, considering that 11025 was a common standard. I used to use 10750 just based off hearing the sounds and thinking that's what had sounded right. Now that I've tried 11025, it sounds more correct and less muddy!)

Additional SIDE NOTE for powershell: Now I've realized that if you're using Windows Powershell, it operates differently than CMD when doing 'for' loops. If you're using powershell, type "cmd" (without the quotation marks) into the command line, then press enter. THEN you can do this batch command I have. If you try to do the batch command without typing cmd and then enter, it'll throw an error at ya. No biggie if you made this mistake, it doesn't break anything for you to make an error like this. Just type cmd and hit enter, then do the batch command step.

<img width="1391" height="115" alt="Step 9 1" src="https://github.com/user-attachments/assets/0a4e70f5-e08a-40e4-94f4-2d6f72d108c4" />

Now for the batch command: enter this into the command line:

for %f in (*.PCM) do sox -t ima -r 11025 -e ima-adpcm "%f" -e signed-integer -b 16 "%~nf.wav"

and press enter.

<img width="1396" height="703" alt="Step 9 2" src="https://github.com/user-attachments/assets/c6dd8c49-b63d-42cf-a0a2-6120bd8a0619" />

10. As soon as you press enter, SoX will scroll through a LOT of lines of code, so don't get spooked. Each one of these is a conversion of one of your PCM (technically ADPCM) files into a WAV file! So, about 634 times it'll scroll. With that done, you can close command prompt window, and you should now have all of the playable WAV files from Lego Racers!!! They should show up in your big folder of PCM files. Wooooo! What an easy time that was.... :1

<img width="750" height="1345" alt="Step 10" src="https://github.com/user-attachments/assets/9ce74199-5fe4-4b80-aaff-1c78697bda56" />


Final thoughts:
I do think that some of the audio maybe has some weird background noise to it, and isn't as clean as it could be. If anyone figures out how to clean these sounds up, I'd love to hear about it! Perhaps using a different program, a different Hz number, or something else.


The goal of this was to have usable sound effect files for music making. I have indeed made some music with these sounds, feel free to check it out:
https://open.spotify.com/track/4EXqAxPw2o3Hdy9iXRzmFn?si=051f6634c7884115

If you have questions / want to contact me, go right ahead!

Discord: davidthecabbage  

