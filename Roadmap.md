# Project Plan 
13 weeks 

9 basic, 20 med, 7 high

36 total

average 2.8 tasks a week - perhaps 4 a week to begin with simpler ones

## Basic (simple changes that should be quick to address)

- [x] Move config file to .config folder in /home

- [x] Swap default on midi autoconnect to second value (add to config file)

- [ ] Recent files list

- [x] Don't take loop & scene change inputs when renaming scenes <- fixed in http://www.subatomicglue.com/seq24/

### 2nd Feb

- [ ] Label keys correctly on loops past bank 1
- [ ] Add note stop/panic button (also reset jack sync?)
- [ ] Add configurable defaults for note length/ grid snap
- [ ] Window title should just have the song name

### 9th Feb

## Medium (bug fixes, smaller new features)

- [ ] With dual screens, remember window placement
- [ ] Darken Song mode (overall dark theme like Ardour?) (user switchable[Jeremy Jongepier])
- [ ] Fix glitch with overlaps in loops

### 16th Feb

- [ ] Session manager fixes <- possibly fixed in 0.93
- [ ] Click time bar to position transport
- [ ] Draw and re-position snap in song mode should behave identically

### 23rd Feb

- [ ] Add one shot loops
- [ ] Horizontal zoom in song mode
- [ ] Add name of scene to the side when in song view

### 1st March

- [ ] Add autosave function
- [ ] Midi send if halfway through note (can be enabled / disabled in
preferences)
- [ ] Draw whole notes instead of cutting off early in song mode loops

### 8th March

- [ ] Loop colouring
- [ ] Fix bug where certain slots cannot contain loops
- [ ] configurable midi control values for start/stop set in RC file [Yvonnick Noel]

### 15th March

- [ ] configurable rows/columns in Live window OR make the whole thing resizable [Yvonnick Noel,Jeremy Jongepier]
- [ ] Add redo in song mode
- [ ] Fix jack sync bug/reset button <- possibly fixed in 0.93

## Challenging (significant new features)

### 22nd March

- [ ] Remove live/song mode disparity [Jeremy Jongepier]
- [ ] Add Record in song mode

### 29th March

- [ ] Add Box select in song editor (REAPER style)
- [ ] Allow splitting of song loops at mouse pointer

### 5th April

- [ ] Vertical scaling in song & edit mode, easier for visually impaired [Tilo Kremer]
- [ ] Relative velocity altering (REAPER style

### 12th April

- [ ] MIDI learn for controllers
- [ ] single window GUI, an IDE style interface [Louigi Verona, several others] <- switchable?

### 19th April

## Dreams (Unlikely to be worked on, but considered)

- [ ] Add JACK midi support [Jeremy Jongepier]
- [ ] Port to Qt [Jeremy Jongepier]
- [ ] Add a double / half time switch for performances