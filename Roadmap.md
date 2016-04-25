Some features are credited to members of the community - their names are in [square brackets]

## Project plan (updated 2nd April)

By each date heading, all preceding tasks should have be completed

- [x] **Qt version has essential seq24 functionality**

    Ensure that Kepler34 has the basic seq24 functionality (sends/receives MIDI, has song & loop editing)
    
### 8th April	    
    
- [x] **Dialog and full saving/loading of user preferences**
	
	Complete the preferences dialog, and ensure saving & loading of settings happens properly

- [x] **Beat indicator**

	Build a proper, visual beat indicator to replace the current placeholder

- [x] **Sequence thumbnails**

	Port over the animated sequence thumbnails from seq24, and add some buttons to the empty sequence slots
		
- [x] **Loop colouring**

    Inspired by other sequencers such as Ableton Live, being able to colour the sequences would aid recognition for live playback - and make the software more enjoyable to use.	

- [x] **Add name of scene to the side when in song view**

    Scenes (sets of sequences) are named at the bottom of the main window. I would like this to be displayed on the side of the song editor too, to allow quicker recognition of the sequence sets.
    
### 15th April        
            
- [x] **Percussion editor**

    Make Kepler34 more useful for programming percussion instruments by adding a hit-based drum sequence editor.
    
- [x] **Add one shot loops**

    It is common in music performance to trigger a sound once on demand, then have it deactivate. This "one-shot" behaviour is currently only possible in seq24 by activating then de-activating a loop. I want to have a key combination that allows the triggering of loops only once, or to have a each loop's default trigger action configurable in the editor. 

- [x] **Midi send if halfway through note (can be enabled / disabled in preferences)**
	
    If the start of a drawn MIDI sequence has a partial note, none of it is sounded. I think it should be played, as is usually the case with other DAWs (e.g. REAPER). Nevertheless, this behaviour will be configurable in the settings.      
    
- [x] **Relative velocity altering (REAPER style)**

    Note velocities are currently redrawn in the sequence editor at the current mouse position - you cannot edit the value, only set it as a completely new one. In the REAPER DAW, it is possible to drag the top of each column to change many note velocities relative to their current position - I miss this functionality in seq24.       

- [x] **Add preference to snap / not snap recorded live sequence changes to sequence length**

    When live sequence changes are recorded to the song data, they are currently not snapped to the sequence length. It should be possible to choose whether or not they do.
    
### 22nd April        

- [x] **Space to toggle playback**

    The spacebar should toggle play/pause in line with other audio apps, rather than the current Space/Escape triggering.
    
- [ ] **Add note stop/panic button (also reset jack sync?)**

    A button to send MIDI-OFF to all note channels will be handy in the case of stuck notes or glitches (within the application or externally). This button could also perform a global Jack sync reset (the need for a sync reset might be lesser if the bug for it is fixed in the 0.93 update).
    I now think I'll rope this in with the "stop" button.

- [ ] **Click time bar to position transport**

    Currently it is not possible to skip to any point in playback - you are only able to restart the playhead at zero by clicking stop, then play. I would like to add the ability to click anywhere on the time ticker at the top of the window to reposition the playhead. If enabled, this change is synchronized to all other Jack connected applications using Jack Sync.
    
- [ ] **Draw and re-position snap in song mode should behave identically**

    It is only possible to draw loops in song mode in multiples on the loop length, e.g. an eight bar loop can only be drawn every eight bars. The only way to get a loop placed outside of these slots is to draw, then drag it to the intended position. It would be handy to be able to start and stop the draw loop sequences anywhere on the sequence roll.

- [x] **Add redo in song mode**

    The sequence editor has full undo/redo support, however the song editor only supports undo. 

- [ ] **Add Box select in song editor (REAPER style)**

    The sequence editor as a left-click box selection tool for editing multiple notes at once - it would be great if this could be done in the song editor too with entire loops - currently Ctrl+Click (one by one) is the only way to multi-select.
	
- [ ] **New logo**
	
    New title logo for Kepler34, other redesigned logos as necessary
    
### 29th April

I aim to finish the main project coding by now, to allow me to devote the rest of my time to the report.               
    
    
### Extras

Features that are not essential to the success of this project, but would be nice to add if I have time at the end. Roughly ordered by priority & ease of implementation. 

- [ ] **Make Qt theme**

	Make a custom Qt style for the whole application, darkening the overall look and feel

- [ ] **Add autosave function**

    Many applications regularly save a backup copy of the currently opened file, to prevent data loss in the event of a system crash. I would like kepler34 to have this functionality as well.

- [ ] **MIDI learn for controllers**

    MIDI signal mappings can currently only be set in the text configuration file, which is not exactly welcoming for novice users. A MIDI learning functionality would be great, as seen in many modern programs - the user presses which MIDI note is to be mapped, and the value is recorded instantly.

- [ ] **Configurable midi control values for start/stop set in RC file [Yvonnick Noel]**

    When using a MIDI loop triggering controller (such as the Novation Launchpad), it is possible to mute and unmute sequences, but is not possible to start and stop playback. Being able to set the MIDI values for these would increase the performance possibilities of the program. 
    
- [ ] **Add configurable defaults for note length / grid snap**

    The note lengths and grip snap granularity are set in each sequence editor window, but the selection is not saved - I would like this to be saved with the project data, and for user defaults to be set in the global preferences.
    
- [ ] **Allow splitting of song loops at mouse pointer**

    Middle-clicking a sequence drawn in the song editor causes it to be split in half - this is currently the only way to achieve short versions of longer loops in seq24. For my program, I would like the mouse pointer to be taken into account too - splitting the loop exactly at the pointer's position. This would allow for very precise loop drawing.
    
- [ ] **With dual screens, remember window placement**

    If you reposition the application windows on two monitors, their position is not remembered for the next startup. Some of my favourite programs do this (e.g. Ardour DAW, QtCreator) and I would like kepler34 to do it also. It would make setting up the workstation much quicker, especially if lots of windows are involved.
    
- [ ] **Export MIDI sequences**

    It should be possible to export single sequences as a MIDI file, to allow migration between song files. Batch export is also an idea
    
- [ ] **Add JACK midi support [Jeremy Jongepier]**

    seq24 currently only implements ALSA MIDI connectivity; a bridging application (a2jmidid) must be used to connect to Jack MIDI applications. Jack MIDI is a more modern and future-proof technology, and adding support to the program would improve performance and make it easier to use. 
	
- [ ] **Add a double / half time switch for performances [Simon Katan]**

    My supervisor suggested having a switch to play notes back at double/half time temporarily. This is inspired by Jazz musicians, and would increase the live performance possibilities with the program.
    
- [ ] **Add MIDI manipulation plugin framework** [Simon Katan]

    Build an extensible MIDI plugin framework into the application, which allows users to author their own MIDI generation/manipulation systems in a simple text file. These rules are then applied to the sequence data to create new sequences, or alter existing ones in an interesting way. 

- [ ] **Follow playhead**

    Add a button in the song/sequence editor that will cause the viewport to follow the playhead

- [x] **Configurable note height for editor** [Louigi Verona]

    Add an option in the preferences, and perhaps in the editor itself, to allow for modification of the note height in the sequence editor
               
### Implemented on-the-fly

These changes are now going to be made as I code the new interface, rather than added individually as isolated features. Some of these are made much easier with Qt, and hence no longer require as much focused attention       
           
- [ ] **Add switch in preferences dialog to expose -manual-alsa-ports**

    It would be much more user-friendly to have this option switchable in the preferences dialog, rather than having to edit it in a text file. I believe the new default for this setting is the one most users will want, but it can't hurt to still have the option available. 
    
- [ ] **Snap to row with notes on when opening the sequence editor**

    When opening a sequence to edit the notes, the view can sometimes be originally focused on empty space, especially if the notes are at a high or low octave. I would like the window to focus on the first note in the sequence to quickly orient the user. 
    
- [x] **Single window GUI, an IDE style interface, switchable in prefs [Louigi Verona, several others]**

    Many users (myself included) find the multiple windowed architecture of the program difficult to use, and would prefer a single window mode. I intend to provide this using tabs at the top of the window. The old interface will still be available in the preferences dialog.     
    
- [x] **Horizontal zoom in song mode**

    In the sequence editing window, it is possible to scale the view of the notes (i.e. zoom in and out). This is not currently possible in the song editor, and I feel it would be beneficial to the user experience to support this. 

- [ ] **Vertical scaling in song & edit mode, easier for visually impaired [Tilo Kremer]**

    The rows containing notes and sequences in both of the editors have non-adjustable heights - which seems to present difficulties for the visually impaired (as reported on the mailing list). Having a vertical zoom would make the application much more usable for these people, and probably everyone else too - especially those on smaller screens.	
	
- [x] **Label keys correctly on loops past bank 1**

    In the main window, keyboard shortcuts are only labelled for sequences on the first window. I do not see why this is the case - someone on the mailing list suggested this was due to there not being enough keys to have mapped to all 1024 possible sequences, but as the shortcuts only affect the ones currently displayed in the main window we only need 32 keys - plenty from a QWERTY keyboard.  
    
    
### Shelved

Feature ideas postponed for various reasons, see the detail for each one. 

- [ ] **Draw whole notes instead of cutting off early in song mode loops**

    I have decided that the song editor will always cut notes off when the sequence drawing contains partial notes, as when the loops can be draw in any length (and not confined by the grid) it will be possible to achieve sequence lengths that are exactly as desired. And besides, cutting notes off early might be desirable on some occasions.
	
- [ ] **Fix jack sync bug/reset button <- possibly fixed in 0.930**

    During my time with the program, I sometimes noticed that the program would get slightly out of step with the main Jack sync, causing timing issues with other software and hardware. 
    According to the changelog, this has allegedly been fixed in the recent update. I will keep an eye out for this buy, and if it appears again I will investigate. Feature shelved for now.
    
- [ ] **Configurable rows/columns in Live window (Yvonnick Noel,Jeremy Jongepier)**

    It was also suggested to make the main window resizeable, but I have decided instead to keep the main window size fixed. Instead, its size will be determined by the number of sequence rows & columns in each set. This will allow the user to different numbers amounts of sequences dependent on their preference and available screen space. 
    It's unlikely I'll have time to do this before the project deadline as it will significantly change how the Live Frame functions - shelved
    
- [ ] **Fix bug where certain slots cannot contain loops**

    Whilst working with the program, I frequently came up against the issue of some slots in the main window not allowing loops to be dragged into them. I would like to try and reproduce this bug if possible, and develop a fix. 
    Now I have adapted the code for moving loops in the Live Frame, the circumstances surrounding this have changed. Shelved. 

### Completed

- [x] **Move config file to .config folder in /home**

    Move the configuration file (.seq24.rc) from the root of the "/~home" folder to "/~home/.config/kepler34/.kepler34rc", in line with most Linux applications.

- [x] **Swap default on for "manual-alsa-ports" to second value (in config file)**

    By default, MIDI ports are not exposed to ALSA (Advanced Linux Sound Architecture) and must be connected inside the program. This was probably intended to aid usability, but as far as I know most users make connections externally using programs like QJackCtl. This is supported by many of the Linux Audio tutorials I have viewed online, and from the community's responses to my proposal - which is to swap the ports to being exposed by default. This value can currently only be changed in the text config file.

- [x] **Recent files list**
    
    Many applications allow the quick access of recently loaded files from the top menu - a feature I have missed in seq24.

- [x] **Don't take loop & scene change inputs when renaming scenes <- fixed in http://www.subatomicglue.com/seq24/**

    When renaming the scene at the bottom of the main window, key presses sill trigger the muting status of loops. This behaviour doesn't make sense and I wish to block it. This seems to be fixed in the subatomicglue.com seq24 build for Windows - I will try and port the code across.

- [x] **Remove live/song mode disparity [Jeremy Jongepier]**

    Currently the program has two playback modes, which are swapped between in the preferences dialog under "Jack Start Mode". "Live mode" ignores the Song Editor's data, and the sequences are started and stopped manually by the user. "Song Mode" plays sequences in the order drawn in the Song Editor, and the user is blocked from changing play states during playback. I originally wanted to make it easier to switch modes (by placing a switch in the main menu), but a member of the community suggested completely removing these modes - and after some thought I decided that this was the way to go.
    
- [x] **Add Record in song mode**

    After removing the playback modes, I want to make it possible to record the triggering of loops into the song editor during playback. This will allow for a more traditional recording workflow - like overdubbing onto tape.
    
- [x] **Port to Qt [Jeremy Jongepier]**

    seq24 is displayed using the GTK2 technology. This was made obsolete many years ago, and the program is still yet to be ported across to GTK3. A member of the community suggested switching to the Qt display system, as used by many other Linux audio applications (such as Qtractor and QJackCtl). This would make the GUI more flexible and allow better cross-platform support
	
- [x] **Window title should just have the song name**

    Curently the program's window title contains the absolute path to the file currently being edited. This is not done by many other applications and seems messy to me - I would rather just display the .midi file name. 
	
