# Your Loop in April

**Interactive Devices Design — Final Project**

**Team:** Youssef Hassan (Solo Project)

![Final Device](./media/16_final_device.jpeg)

## 1. Project Overview

### Big Idea and Motivation

Your Loop in April is an audio mixer and playback controller powered by a Raspberry Pi. The idea behind this project came from my own experience practicing the piano.

When I practice a piece, I sometimes want to listen to a reference recording while playing the piano myself. To hear both, I have to wear earphones connected to my phone underneath a pair of headphones connected to my piano, which becomes quite uncomfortable during longer practice sessions. On top of that, I constantly have to go back to my laptop or phone to pause the recording, adjust its speed or volume, or go back to a specific part of the song that I want to practice.

I wanted to build a physical device that would allow me to do all of this without interrupting my practice session.

The device takes the live audio output from my digital piano and combines it with a reference track stored on the Raspberry Pi. The user can hear both audio sources through the same pair of headphones. Since the device uses a standard audio input, it is not limited to the piano and can work with other electronic instruments that have a compatible audio output.

The user can also turn off the reference track completely and continue to listen to their instrument normally without having to disconnect anything.

To avoid unnecessary audio processing during playback, the Raspberry Pi uses tracks that have already been preprocessed at different speeds. This allows the user to slow down a reference track without changing its pitch.

### Main Features

- Listen to a live instrument and a reference track through the same pair of headphones.
- Switch between multiple preloaded reference tracks.
- Adjust the volume of the reference track independently of the instrument's volume.
- Adjust the speed of the reference track without changing its pitch.
- Switch between predefined musical sections within each track.
- Loop a selected section continuously.
- Start and stop playback of a section.
- View the selected track, section, speed, and volume on an OLED screen.

### Behind the Name — Your Loop in April

Since this project is related to one of my hobbies, playing the piano, I also wanted to give it a name that meant something to me personally.

One of my favorite anime series is *Your Lie in April*, which revolves around music and, more specifically, playing the piano. I decided to use its title as inspiration for the name of my device, with a small play on words.

I replaced "Lie" with "Loop" as a reference to one of the main features of the device, which allows the user to repeatedly loop specific sections of a musical piece while practicing.

## 2. Project Planning

### Project Timeline

**November 9–11:** Develop the initial project concept and decide on the main interactions that I want the device to support.

**November 11–15:** Figure out what I can accomplish with the hardware I already have and order the missing components, particularly the USB sound card.

**November 16–25 (including class working sessions):** Work on an initial prototype and figure out how to fit all the electronic components together. Write the main Python scripts that connect the physical controls to the preprocessed audio files and test the volume, speed, playback, and looping functionality.

**Thanksgiving Break:** Go from the initial prototype to the actual physical device. Take measurements of the components, design and 3D print the enclosure, and organize the internal wiring. Start testing the device with other people.

**Week of December 1 (Functional Check-off):** Demonstrate the core functionality of the device to the teaching team.

**December 2–6:** Continue testing the device, collect feedback, and make any necessary changes. Work on the appearance of the device and add labels to the front panel so that users can understand the controls without me having to explain them.

**December 7:** Final project presentation in class.

**December 14:** Finalize the GitHub repository, documentation, and demonstration video.

### Fallback Plan

The most important part of the project was to make sure that the user could hear both their instrument and the reference track through the same pair of headphones.

One concern was whether the Raspberry Pi would be able to change the speed of the audio in real time without introducing delays or affecting playback. To avoid this problem, I decided to preprocess the tracks at different speeds beforehand.

If I ran into difficulties with some of the other features, my fallback would have been to focus on basic audio playback, volume control, and play/pause functionality before adding track selection and section looping.

If I was unable to finish the 3D-printed enclosure in time, I could still demonstrate the functionality of the device with a temporary prototype enclosure.

## 3. Materials and Components

### Purchased Components

After looking at the components that I already had from the course starter kit, I realized that I only needed to purchase two additional items:

- Behringer UCA222 USB sound card — $25
- Standard RCA audio cables — $10

**Total additional cost: $35**

[Behringer UCA222 Product Page](https://www.behringer.com/en/products/0805-AAG)

I decided to purchase the Behringer UCA222 because it had good reviews regarding audio quality and low-latency monitoring. It was also relatively small and had all the connections that I needed for the project.

The sound card allows me to connect the instrument through RCA cables, connect the Raspberry Pi through USB, and connect the headphones through its headphone jack.

### Components I Already Owned

- **Raspberry Pi 5:** Runs the Python scripts, stores the reference tracks, and handles all the interactions with the user.

- **Qwiic pHAT:** Allows me to connect the Qwiic components to the Raspberry Pi.

- **Qwiic Joystick:** Controls the volume and speed of the reference track and allows the user to switch between songs.

- **Qwiic Rotary Encoder:** Allows the user to select a musical section and start or stop playback.

- **0.91-inch OLED Screen:** Displays the name of the reference track, the selected section, the speed, and the volume.

- **Three Qwiic 4-pin JST cables:** Connect the joystick, rotary encoder, and OLED screen to the Raspberry Pi through the Qwiic pHAT.

- **USB-C power cable and power supply:** Powers the Raspberry Pi.

- **Wired headphones:** Connect to the Behringer sound card.

- **Digital piano:** The instrument that I used to develop and test the device.

- **3.5 mm to 1/4-inch audio adapter:** An optional component that I used to disable the built-in speakers of my digital piano.

I also used 3D-printing material from the Maker Lab, four screws to close the enclosure, tape to secure the components and cables, and paper and glue for the front panel.

The audio adapter is not necessarily required. My digital piano still plays audio through its built-in speakers even when the RCA cables are connected. To disable the speakers, I simply plug the adapter into the piano's headphone port and leave the other end of the adapter empty. This allows me to hear the piano exclusively through the headphones connected to the Behringer.

Depending on the instrument, there may be other ways to disable its built-in speakers.

## 4. Hardware Connections

Before I started working on the physical design of the device, I wanted to figure out exactly how all the components would connect to each other.

![Hardware Connections Diagram](./media/02_hardware_connections.jpeg)

The connections can be divided into two categories: the connections that the user is responsible for and the connections that are already made inside the device.

### External Connections

The user only needs to make three main connections:

- Connect the instrument's audio output to the Behringer sound card through the RCA cables.
- Connect a pair of headphones to the headphone jack of the Behringer.
- Connect the Raspberry Pi's USB-C power cable to a power outlet.

The user can also plug the empty audio adapter into the instrument if they want to disable its built-in speakers.

### Internal Connections

Inside the enclosure, the Raspberry Pi is connected to the Behringer through USB.

The Raspberry Pi also has a Qwiic pHAT, which is connected to the Qwiic joystick, rotary encoder, and OLED screen through three Qwiic cables. All three components communicate with the Raspberry Pi through the same I2C bus.

The instrument audio is monitored directly through the Behringer, while the reference track is sent from the Raspberry Pi to the Behringer through USB.

One of the advantages of this setup is that the live instrument audio does not have to go through my Python script. The user can also change the volume of the reference track independently of the instrument's volume.

## 5. Design and Development Process

### 5.1 Initial Enclosure Concept

Now that I had figured out the hardware connections, the next step was to determine how I could fit all the components into a single enclosure.

The following sketch shows how I initially imagined the device.

![Initial Enclosure Sketch](./media/01_initial_sketch.jpeg)


One of the features that I wanted to include from the beginning was a hanger.

Since I was mainly designing this device to use with my digital piano, I thought that the best place to put it would be on the supporting bar of the piano stand.

The device needs to be close enough to the user so that they can easily reach the controls and connect their headphones. However, if I placed the device on top of the piano, the headphone cable would go over the instrument and could get in the way while playing.

By placing the device underneath the piano and in front of the user, I could keep the headphone cable away from the keys and still have the controls within reach.

### 5.2 Initial Component Arrangement

Before I started designing the enclosure, I experimented with different ways to fit the Behringer sound card, Raspberry Pi, joystick, rotary encoder, and OLED screen together.

![Initial Component Arrangement](./media/03_initial_assembly.jpeg)

![Initial Component Arrangement Second View](./media/04_initial_assembly.jpeg)


The idea was to fit all the components in a way where the user would only have access to the parts that they actually needed to interact with.

From the front, the user would have access to the joystick, rotary encoder, and OLED screen.

From the top, the user would have access to the headphone jack and the USB-C power connection.

From the bottom, the user would have access to the RCA inputs that connect to the instrument.

After experimenting with different arrangements, I found that the most compact solution was to place the three interactive components in front of the Behringer and place the Raspberry Pi behind the Behringer.

This allowed me to fit everything into a smaller enclosure compared to placing the Raspberry Pi and Behringer next to each other.

### 5.3 Detailed Enclosure Measurements

Once I had a general idea of how I wanted to arrange all the components, I started taking more precise measurements.

I needed to account for the dimensions of the Raspberry Pi, Behringer sound card, joystick, rotary encoder, and OLED screen, as well as the exact locations of the different ports and connections.

I also had to leave enough space for the internal wiring, particularly the USB cable that connects the Behringer to the Raspberry Pi.

I worked on more detailed sketches of the different faces of the enclosure. These sketches helped me determine the dimensions and locations of all the openings that I needed.

The sketches below show the final measurements of the enclosure, including the changes that I made throughout the design process.

All measurements are in millimeters.

The overall dimensions of the final enclosure are:

- Width: 184.6 mm
- Height: 71.6 mm, excluding the hanger
- Depth: 84.1 mm, excluding the front lid
- Front lid thickness: 3 mm
- Wall thickness: 3 mm
- Total depth with the lid attached: 87.1 mm
- Total height including the hanger: approximately 111.6 mm


![Front Face Measurements](./media/05_dimensions_front.jpeg)

The front lid contains the openings for the joystick, rotary encoder, OLED screen, and four screws.


![Top and Bottom Face Measurements](./media/06_dimensions_top_bottom.jpeg)

The top face contains the openings for the headphone jack of the Behringer and the USB-C power port of the Raspberry Pi.

The hanger is also attached to the top of the enclosure near the back.

The bottom face has an opening for the RCA inputs of the Behringer, which connect the instrument to the device.

![Left and Right Face Measurements](./media/07_dimensions_left_right.jpeg)

The left face has an opening that allows the user to access the power button of the Raspberry Pi without removing the front lid.

The right face has an opening for an additional USB connection to the Raspberry Pi. This was originally intended for a possible foot pedal.

![Back Face and Hanger Measurements](./media/08_dimensions_internal.jpeg)

The back face does not require any openings.

The hanger was designed around the diameter of the supporting bar of my piano stand, which measures approximately 25 mm. I added some extra clearance so that the device could fit around the bar without being too tight.


### 5.4 Enclosure Design and 3D Models

Now that I had the measurements and sketches of the different faces of the enclosure, I could move on to the 3D design.

The enclosure consists of two separate parts:

- The main enclosure, which contains all the electronic components and includes the hanger.
- The front lid, which has openings for the joystick, rotary encoder, OLED screen, and four screws.

I wanted the front lid to be removable so that I could easily access the electronic components if I needed to fix a connection or make any changes to the device.

The following screenshots show the final 3D models in Bambu Studio.

![Main Enclosure STL Model](./media/09_enclosure_stl.jpeg)


![Front Lid STL Model](./media/10_lid_stl.jpeg)


The final STL files are available below:

- [Main Enclosure with Hanger](./enclosure_base_with_hanger.stl)
- [Front Lid](./enclosure_lid.stl)

### 5.5 Design Changes and Iterations

Throughout the development of the device, I tested the placement of the components and the functionality myself. This helped me identify several problems with the initial design before I moved on to the final version.

**Increasing the Width of the Enclosure**

After I purchased the Behringer sound card, I realized that its USB cable was permanently attached to the sound card.

The cable was also much longer and thicker than I had anticipated.

Although the Behringer and Raspberry Pi themselves did not take up much space, I needed additional space to fit the excess USB cable that connects the two devices.

I therefore decided to increase the width of the enclosure and leave some empty space on the right side specifically for cable storage.

This turned out to be a useful decision because I was able to organize the cable without having to force it between the other electronic components.

**Changing the Location of the OLED Screen**

In my initial sketch, I wanted to place the OLED screen above the joystick and rotary encoder.

However, after I increased the width of the enclosure, I realized that there would be a large amount of unused space on the right side of the front lid.

I therefore decided to move the OLED screen to the right of the joystick and rotary encoder. This allowed me to make better use of the space and gave the front of the device a more balanced appearance.

**Adding an Opening for the Raspberry Pi Power Button**

Another important update to the initial design was the addition of an opening on the left side of the enclosure.

While I was testing how the components would fit inside the enclosure, I realized that I would no longer have access to the power button of the Raspberry Pi once the front lid was attached.

I added an opening in the location of the power button so that I could access it without having to open the enclosure. This allows me to use the Raspberry Pi's power button to initiate its shutdown procedure before unplugging the power cable.

**Adding an Optional USB Connection**

I also added another opening on the right side of the enclosure to allow access to one of the USB ports of the Raspberry Pi.

The original idea behind this opening was to potentially connect a USB foot pedal, which would allow the user to start and stop playback without having to remove their hands from the instrument.

However, after I tested the rotary encoder as the main playback control, I found that it worked well enough for my needs.

I decided not to spend additional money on a foot pedal, but I kept the opening in the enclosure in case I wanted to add this feature in the future.

### 5.6 3D Printing and Physical Assembly

Once I was satisfied with the design of the enclosure, I printed both parts at the Cornell Tech Maker Lab. The printer I used was the Bambu Lab H2S.

![3D Printed Enclosure and Lid](./media/11_printed_enclosure.jpeg)

I first placed the Behringer toward the front of the enclosure and the Raspberry Pi behind it.

I then wrapped the excess USB cable, secured it with tape, and placed it in the empty space on the right side of the enclosure.

I made sure that both devices were positioned correctly so that their ports lined up with the corresponding openings on the top, bottom, and sides of the enclosure.

![Internal Assembly](./media/12_internal_assembly.jpeg)


The next step was to attach the joystick, rotary encoder, and OLED screen to the back of the front lid.

![Front Lid Assembly](./media/13_lid_assembly.jpeg)


I secured the components behind their corresponding openings and connected them to the Raspberry Pi through the Qwiic cables.

Finally, I attached the front lid to the rest of the enclosure with four screws that I found at the Maker Lab.

The front lid was designed with 4 mm screw clearance holes and 10.6 mm recesses for the screw heads. The recesses are 2 mm deep, and the screw posts inside the enclosure have 3 mm pilot holes. I selected screws from the Maker Lab that fit the printed enclosure.

### 5.7 First Fully Assembled Device

![First Fully Assembled Device](./media/14_assembled_device.PNG)

The picture above shows the device after I assembled all the components, connected the external cables, and placed it on the supporting bar of my piano stand.

Notice that there are only three main external connections:

- The RCA cables at the bottom connect the instrument to the Behringer.
- The black cable at the top connects the user's headphones to the Behringer.
- The white USB-C cable at the top powers the Raspberry Pi.

All the other components and cables are contained inside the enclosure.

At this point, the device was fully functional, but I still wanted to improve its appearance and make the different controls easier to understand.

### 5.8 Front Panel Design

One thing I noticed when other people tested the device was that I had to explain what each joystick direction did and what would happen if they turned or pressed the rotary encoder.

Without any labels, there was no way for a new user to know what the different controls were responsible for.

I therefore decided to work on a front panel design that I could print and glue directly onto the enclosure.

![Digital Front Panel Design](./media/15_front_panel_design.jpeg)

I wanted the design to be relatively simple and match the black color of the enclosure. I also wanted to include the name of the project and a few visual elements related to music and looping.

More importantly, I included labels and symbols that explain the different interactions:

- Volume and speed controls around the joystick.
- An instruction that explains how to switch between reference tracks.
- Instructions for the rotary encoder.
- Play and pause symbols.
- A label for the OLED screen.
- A loop symbol and an audio waveform.
- The project name and tagline.

I based the dimensions of the design on the measurements of the front lid so that the openings would match the locations of the physical components.

I printed the design on paper at its actual size, cut out the necessary openings, and glued it onto the front of the device.

![Final Device with Front Panel](./media/16_final_device.jpeg)


The main goal of the front panel was not just to make the device look nicer, but also to allow users to understand how to use it without me having to explain every interaction beforehand.

## 6. Final Device and User Interactions

The device has two main physical controls and an OLED screen that provides feedback to the user.

### Joystick

The joystick is responsible for all the interactions related to the reference track itself.

- Move the joystick up or down to adjust the volume.
- Move the joystick left or right to adjust the playback speed.
- Press the joystick to switch to the next reference track in the library.

The volume can be adjusted between 0% and 100% in increments of 5%.

The final version of the device supports four different playback speeds: 100%, 95%, 90%, and 85%.

I decided to use relatively small differences between the speeds so that the user could gradually work their way up to the original speed of the track while practicing.

### Rotary Encoder

The rotary encoder is responsible for the interactions related to musical sections.

- Rotate the encoder to switch between the predefined sections of the selected track.
- Press the encoder to start or stop playback of the selected section.

Once playback starts, the selected section loops by default.

If the user stops playback and presses the encoder again, the section starts from the beginning rather than from the exact point where it was stopped.

This is useful because the main purpose of the device is to practice the same musical phrase multiple times.

If the user changes the selected section or the playback speed while a track is playing, the playback also restarts from the beginning of the selected section.

### OLED Screen

The OLED screen displays three lines of information:

- The name of the selected reference track.
- The name of the selected section.
- The current playback speed and volume.

If the name of a track or section is too long to fit on the screen, the text automatically scrolls horizontally so that the user can read the full name.

### Example of a Practice Session

Once the instrument, headphones, and power cable are connected and the main script is running, the user can press the joystick to select the reference track that they want to practice.

They can then use the rotary encoder to select a specific section and use the joystick to adjust the speed and volume.

Once they are satisfied with the settings, they can press the encoder and start practicing alongside the reference track.

The selected section will continue to loop until the user stops playback or changes the selected section.

If the user wants to practice without the reference track, they can simply stop its playback and continue to hear their instrument through the headphones.

## 7. Software Implementation

There are two main Python scripts responsible for the functionality of the device.

The first script preprocesses the reference tracks, while the second script handles the actual interactions with the user and controls audio playback.

### 7.1 preprocess_tracks.py

[Source Code](./preprocess_tracks.py)

One of the main things that I wanted to avoid was having the Raspberry Pi constantly process the audio in real time whenever the user changed the playback speed.

Instead, I decided to preprocess the reference tracks at different speeds before the user starts their practice session.

The `preprocess_tracks.py` script does the following:

- Looks for audio files in the `raw_tracks/` folder.
- Creates an entry for each new track in `songs_manifest.json`.
- Uses FFmpeg's `atempo` filter to generate four different versions of each track at 100%, 95%, 90%, and 85% speed without changing its pitch.
- Converts the audio files to stereo WAV files with a sample rate of 48 kHz and 16-bit PCM encoding.
- Saves the generated files in the `processed_tracks/` folder.
- Updates the JSON file with the paths to the generated audio files.

The script currently supports MP3, WAV, FLAC, M4A, and OGG audio files.

This approach means that whenever the user changes the playback speed, the Raspberry Pi only needs to switch to another audio file instead of modifying the speed of the audio in real time.

The user can also specify which songs they want to preprocess at the bottom of the script.

```python
if __name__ == "__main__":
    new_songs = []
    main(new_songs)
```

For example, if the user only wants to preprocess two new songs that they added to the `raw_tracks/` folder, they can change the list to:

```python
new_songs = ["song1.mp3", "song2.mp3"]
```

If the list is empty, the script will preprocess all the songs in the folder.

The script also preserves the checkpoints that have already been defined for existing tracks in the JSON file.

### 7.2 songs_manifest.json

[Song Manifest](./songs_manifest.json)

This JSON file contains all the information about the reference tracks that the user has loaded onto the device.

For each track, the file contains:

- A unique ID.
- The title of the track.
- The location of the original audio file.
- The default playback speed.
- A list of predefined musical sections, which I refer to as checkpoints.
- The locations of the different preprocessed versions of the track.

Most of this information is automatically generated by `preprocess_tracks.py`.

However, the user needs to manually edit the checkpoints for each track based on the sections that they want to practice.

The following is an example of one of the tracks in my JSON file.

```json
{
  "songs": [
    {
      "id": "Elegy_for_Rem_ReZero_Piano Cover",
      "title": "Elegy For Rem Re:Zero Piano Cover",
      "source": "raw_tracks/Elegy_for_Rem_ReZero_Piano Cover.mp3",
      "default_speed": 1.0,
      "checkpoints": [
        {
          "name": "Full Track",
          "start": 0.0,
          "end": null
        },
        {
          "name": "Subaru Walks To Mansion",
          "start": 0.0,
          "end": 82.0
        },
        {
          "name": "Sleep Along With My Daughter",
          "start": 74.0,
          "end": 148.0
        },
        {
          "name": "Credit Roll",
          "start": 142.0,
          "end": 200.0
        }
      ],
      "rendered_files": {
        "100": "processed_tracks/Elegy_for_Rem_ReZero_Piano Cover/speed_100.wav",
        "95": "processed_tracks/Elegy_for_Rem_ReZero_Piano Cover/speed_95.wav",
        "90": "processed_tracks/Elegy_for_Rem_ReZero_Piano Cover/speed_90.wav",
        "85": "processed_tracks/Elegy_for_Rem_ReZero_Piano Cover/speed_85.wav"
      }
    }
  ]
}
```

Each checkpoint has a name, a start time, and an end time.

All timestamps are given in seconds and correspond to the original track at 100% speed.

The first checkpoint, Full Track, is automatically added by the preprocessing script. Its end time is set to `null`, which means that playback continues until the end of the audio file.

The script also generates two example checkpoints that the user can replace with their own sections.

The sections do not necessarily have to be consecutive. They can also overlap, which can be useful if the user wants to practice the transition between two parts of a song.

The rest of the information, including the paths to the preprocessed audio files, does not need to be manually changed.

### 7.3 practice_mixer.py

[Source Code](./practice_mixer.py)

This is the main Python script that the user needs to run once everything is connected and the reference tracks have been preprocessed.

The script is responsible for:

- Initializing the joystick, rotary encoder, and OLED screen.
- Loading all the reference tracks and checkpoints from the JSON file.
- Keeping track of the selected track, section, speed, and volume.
- Reading the physical inputs from the user.
- Controlling audio playback.
- Updating the OLED screen.

**Hardware Initialization**

The script first initializes the I2C connection, which allows the Raspberry Pi to communicate with all three Qwiic components.

The OLED screen has a resolution of 128 by 32 pixels, and the rotary encoder uses the I2C address `0x36`.

The script also checks that the joystick is properly connected before it starts the main loop.

**Audio Playback**

The script uses FFplay to play the preprocessed audio files.

I created an `AudioPlayer` class that is responsible for starting and stopping the audio process whenever necessary.

Whenever the user selects a different speed or section while a track is playing, the script stops the current audio process and starts a new one with the correct audio file and timestamps.

FFplay is configured to loop the selected audio section by default.

**Timestamp Scaling**

One thing that I had to account for was that the timestamps of the original track would no longer be the same in the slower versions of the track.

For example, a section that starts at 60 seconds in the original track will not start at 60 seconds in the 85% speed version.

To account for this, the script scales the timestamps using the following formula:

```python
scaled_timestamp = original_timestamp * (100 / speed_percentage)
```

In this example, the section would start at approximately 70.59 seconds in the 85% speed version.

This means that the user only needs to define the checkpoints once, based on the original track, regardless of which speed they decide to use.

**Volume Control**

The script uses `pactl` to adjust the volume of the Raspberry Pi's audio output.

One important thing that I wanted to make sure of was that the user could adjust the volume of the reference track without interrupting its playback.

Unlike a change in speed or section, a change in volume does not require the audio process to restart.

Since the instrument audio is monitored directly through the Behringer, the volume of the reference track can also be changed without affecting the volume of the instrument.

**User Inputs**

The script continuously reads the horizontal and vertical positions of the joystick, the joystick button, the position of the rotary encoder, and the rotary encoder button.

I used thresholds for the joystick so that small movements would not accidentally change the volume or speed.

I also added short delays between adjustments so that the values would not change too quickly if the user held the joystick in one direction.

For both buttons, the script keeps track of their previous state so that a single press does not trigger the same action multiple times.

**OLED Screen**

The script uses the Pillow library to create the content displayed on the OLED screen.

One issue with the OLED was that some reference track names and section names were too long to fit on the screen.

To solve this, I added a function that automatically scrolls the text horizontally whenever it exceeds the width of the screen.

## 8. How to Recreate and Use the Device

### Step 1: Set Up the Raspberry Pi

I used a Raspberry Pi 5 with a Debian-based Linux operating system.

The current Python scripts require Python 3.10 or later.

The system packages that need to be installed on the Raspberry Pi are listed in the following file:

[SYSTEM_DEPS.MD](./SYSTEM_DEPS.MD)

These include the packages required for audio preprocessing, playback, and volume control.

Make sure that I2C is enabled on the Raspberry Pi so that it can communicate with the Qwiic components.

### Step 2: Set Up the Python Environment

The Python packages required to run both scripts are listed in:

[requirements.txt](./requirements.txt)

From the main project directory, create a Python virtual environment:

```bash
python3 -m venv april_env
```

Activate the environment:

```bash
source april_env/bin/activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

The environment only needs to be created once. For future sessions, the user only needs to activate it again before running the scripts.

### Step 3: Print and Assemble the Enclosure

Print the following two STL files:

- [Main Enclosure with Hanger](./enclosure_base_with_hanger.stl)
- [Front Lid](./enclosure_lid.stl)

Place the Behringer toward the front of the enclosure and the Raspberry Pi behind it, as shown in the assembly pictures in Section 5.6.

Connect the Behringer to the Raspberry Pi through USB and organize the excess cable in the empty space on the right.

Attach the joystick, rotary encoder, and OLED screen behind the front lid and connect them to the Raspberry Pi through the Qwiic pHAT.

Make sure all the ports line up with the corresponding openings before closing the enclosure with the four screws.

The front panel design can also be printed on regular paper at 100% scale, cut out, and glued onto the front lid.

[Front Panel Design](./Your_Loop_In_April_front_panel.pdf)

### Step 4: Add Reference Tracks

Place the audio files of the reference tracks that you want to use in the `raw_tracks/` folder.

If you only want to preprocess specific songs, modify the `new_songs` list at the bottom of `preprocess_tracks.py`.

Run:

```bash
python preprocess_tracks.py
```

The script will generate the different speed versions of the tracks and save them in the `processed_tracks/` folder.

It will also automatically update `songs_manifest.json`.

This step only needs to be repeated when the user wants to add new tracks or regenerate the existing audio files.

### Step 5: Define the Sections of Each Track

Open `songs_manifest.json` and find the entry corresponding to the reference track that you just added.

Edit the checkpoints based on the parts of the track that you want to practice.

For example:

```json
"checkpoints": [
  {
    "name": "Full Track",
    "start": 0.0,
    "end": null
  },
  {
    "name": "Intro",
    "start": 0.0,
    "end": 20.0
  },
  {
    "name": "Chorus",
    "start": 45.0,
    "end": 75.0
  }
]
```

Remember that the timestamps need to correspond to the original track at 100% playback speed.

Save the JSON file before running the main script.

### Step 6: Connect the Device

Connect the RCA cables from the instrument to the Behringer, connect your headphones to the Behringer, and plug the Raspberry Pi into a power outlet.

Make sure that direct monitoring is enabled on the Behringer and that the Behringer is selected as the default audio output of the Raspberry Pi.

If necessary, the user can check the available audio outputs by running:

```bash
pactl list short sinks
```

The Behringer can then be selected as the default output through the Raspberry Pi's audio settings or by running:

```bash
pactl set-default-sink SINK_NAME
```

Replace `SINK_NAME` with the name of the Behringer audio output from the previous command.

### Step 7: Run the Main Script

The main script currently needs to be launched manually. It does not automatically start when the Raspberry Pi is powered on.

From the main project directory, activate the Python environment:

```bash
source april_env/bin/activate
```

Then run:

```bash
python practice_mixer.py
```

The OLED screen should now display the first available reference track, its default speed, the selected section, and the initial volume of 75%.

The device is now ready to use.

To stop the script, press `Ctrl+C` in the terminal. This will stop the audio process and clear the OLED screen.

Make sure to safely shut down the Raspberry Pi before unplugging its power cable.

## 9. Repository Structure

The following is an overview of all the main files and folders in the repository.

```text
.
├── README.md
├── SYSTEM_DEPS.MD
├── requirements.txt
├── practice_mixer.py
├── preprocess_tracks.py
├── record_both.sh
├── songs_manifest.json
├── enclosure_lid.stl
├── enclosure_base_with_hanger.stl
├── Your_Loop_In_April_front_panel.pdf
├── april_env/
├── raw_tracks/
├── processed_tracks/
└── media/
    ├── 01_initial_sketch.jpeg
    ├── 02_hardware_connections.jpeg
    ├── 03_initial_assembly.jpeg
    ├── 04_initial_assembly.jpeg
    ├── 05_dimensions_front.jpeg
    ├── 06_dimensions_top_bottom.jpeg
    ├── 07_dimensions_left_right.jpeg
    ├── 08_dimensions_back_hanger.jpeg
    ├── 09_enclosure_stl.jpeg
    ├── 10_lid_stl.jpeg
    ├── 11_printed_enclosure.jpeg
    ├── 12_internal_assembly.jpeg
    ├── 13_lid_assembly.jpeg
    ├── 14_assembled_device.PNG
    ├── 15_front_panel_design.jpeg
    └── 16_final_device.jpeg
```

**README.md:** Contains the documentation of the project, including the project plan, design process, hardware connections, software implementation, and user feedback.

**SYSTEM_DEPS.MD:** Contains the system packages that need to be installed on the Raspberry Pi.

**requirements.txt:** Contains the Python packages required to run the scripts.

**practice_mixer.py:** The main script that handles all the interactions with the user and controls audio playback.

**preprocess_tracks.py:** The script that preprocesses the reference tracks at different speeds.

**record_both.sh:** A temporary script that I used to record the audio for the demonstration video. This script is not required to use the device normally.

**songs_manifest.json:** Contains all the information about the reference tracks, including their predefined sections and the locations of their preprocessed audio files.

**enclosure_lid.stl:** The STL file of the front lid.

**enclosure_base_with_hanger.stl:** The STL file of the main enclosure with the hanger.

**Your_Loop_In_April_front_panel.pdf:** The design that I printed and glued onto the front of the device.

**april_env/:** The Python virtual environment that I used during development. It can be recreated using `requirements.txt`.

**raw_tracks/:** The folder where the user places the original audio files of their reference tracks.

**processed_tracks/:** The folder that contains the different speed versions of each track generated by the preprocessing script.

**media/:** Contains the original sketches, hardware connections diagram, enclosure measurements, screenshots of the 3D models, pictures of the assembly process, front panel design, and pictures of the final device.

## 10. User Testing and Feedback

### 10.1 First Round of User Testing

During Thanksgiving break, I tested the device with two of my friends.

One difficulty that I ran into was finding users who actually played the piano or another instrument. I did not personally know anyone at Cornell Tech who played an instrument and was available to test the device, and neither of my friends played the piano.

Because of this, it was difficult to get detailed feedback from the perspective of a musician who would regularly use the device during practice sessions.

I therefore decided to focus more on the usability of the device and the different interactions that it supports. I also tested the musical practice experience myself throughout the development of the project.

I asked my friends to try the following tasks:

- Connect the instrument, headphones, and power cable to the device.
- Switch between the available reference tracks.
- Select different musical sections within a track.
- Adjust the playback speed.
- Adjust the volume of the reference track.
- Start and stop playback of a section.
- Listen to both the instrument and the reference track.
- Read the information displayed on the OLED screen.
- Try using the device while it was attached to the piano stand.

At the time of this testing, I had not yet added the front panel design that explains the different controls.

I therefore had to explain all the interactions to them beforehand. In particular, I had to explain what each direction of the joystick did and what would happen if they rotated or pressed the encoder.

Although they were able to use the device after my explanation, I realized that someone who had never used it before would have difficulty figuring out the controls on their own.

This was one of the main reasons why I later decided to add instructions directly onto the front panel of the device.

### 10.2 Feedback and Observations

**Location and Visibility of the OLED Screen**

One of the main issues that came up during testing was the visibility of the OLED screen when the device was attached to the supporting bar of the piano stand.

Since the user is sitting above the device, it is difficult to read the small OLED screen from their normal playing position.

The user may have to temporarily lift the device or change their viewing angle whenever they want to select a different reference track or musical section.

Although this is not ideal, it is still manageable because the user will generally select their reference track and section before they start playing.

Once the user starts practicing a section, they do not necessarily need to look at the screen again. They can simply press the rotary encoder whenever they want to start or stop playback.

If I were to redesign the enclosure, I would consider placing the OLED screen at an angle that makes it easier to read from above.

**Size of the OLED Screen**

Another piece of feedback was that the OLED screen could be bigger, especially for users who have difficulty reading small text.

I originally decided to use the 0.91-inch OLED screen because I already had it available from the course starter kit.

Although it was sufficient to display all the information that I needed, a bigger screen would make the device easier to use and would reduce the need to scroll through long track names.

**Process of Adding New Reference Tracks**

Another issue that came up was the process of adding new songs to the device.

Currently, the user has to obtain an audio file of the reference track, place it in the correct folder, run the preprocessing script, and manually edit the JSON file to define the sections that they want to practice.

This entire process essentially needs to be done from a laptop or through a terminal.

Although this works well enough for my own use, I understand why it may be tedious for another user, especially someone who does not have much experience with Python or JSON files.

Ideally, there would be a separate interface where the user could simply upload an audio file and select the start and end points of each section without having to modify any of the files manually.

**Audio Performance and Main Functionality**

The feedback regarding the main functionality of the device was positive.

My friends were able to hear both the instrument and the reference track through the same pair of headphones, and no noticeable audio delay was reported during the tests.

They liked the ability to change the speed of the reference track without noticeably affecting its pitch and to independently adjust its volume without affecting the instrument's volume.

They also liked the ability to select a section and have it repeat automatically instead of having to manually go back to the same point in the recording every time.

Although my friends did not play the piano, they were still able to understand how these features could be useful during a practice session.

From my own experience with the device, the section looping functionality is probably the most useful feature of the project, since it allows me to repeatedly practice a particular part of a piece without having to constantly interact with another device.

### 10.3 Changes Following Testing

Throughout the development of the project, I tested the device myself to make sure that the hardware arrangement, physical controls, and audio functionality worked as expected.

These tests helped me make several of the design decisions described earlier, such as increasing the width of the enclosure, changing the location of the OLED screen, and adding an opening for the Raspberry Pi's power button.

However, the first round of user testing with my friends helped me identify another issue that I had not really considered before.

Since I had developed the device myself, I already knew what every control did. For someone who had never used the device before, it was not obvious what the joystick and rotary encoder were responsible for.

To address this problem, I designed the front panel described in Section 5.8. I added instructions around the physical controls so that users could figure out the different interactions on their own.

I then wanted to test whether this change actually made the device easier to use.

### 10.4 Second Round of User Testing

After I added the front panel design, I conducted another round of testing with a third user, who was one of my classmates.

This time, I wanted to see whether someone who had never used the device before could figure out all the interactions without me explaining the controls.

I only explained how to set up the device, which included connecting the instrument, headphones, and power cable. Once the device was running, I let the user experiment with the different controls on their own.

Unlike the first round of testing, I did not explain what the joystick or rotary encoder did beforehand.

The user was able to figure out how to switch between reference tracks, adjust the volume and speed, select different musical sections, and start and stop playback.

They were also able to use the information displayed on the OLED screen to understand how their interactions affected the current playback settings.

Overall, the second round of testing went well. The user was able to experiment with all the main features of the device without needing additional instructions from me.

Although this was a small test with a different participant, it suggested that the labels on the front panel were useful and that someone who had never interacted with the device before could understand its main functionality on their own.

### 10.5 Reflection on User Testing

In total, I tested the device with three users across two rounds of testing, in addition to the tests that I conducted myself throughout the development of the project.

The first round helped me identify some of the limitations of the device, particularly the lack of instructions for the physical controls, the visibility and size of the OLED screen, and the process of adding new reference tracks.

I was able to address the first issue through the front panel design, and the second round of testing allowed me to evaluate whether this change was useful.

The other issues are things that I would consider if I were to continue working on the project.

One limitation of my user testing is that I was not able to get enough feedback from experienced musicians. Although the tests were useful for evaluating the usability and interactions of the device, I would still like to test it with more people who regularly practice an instrument.

## 11. Demonstration Video

The following video demonstrates the functionality of Your Loop in April and how the device can be used during a piano practice session.

Click on the image below to watch the demonstration video.

[![Your Loop in April Demonstration Video](https://img.youtube.com/vi/osUrbWk0h8k/0.jpg)](https://www.youtube.com/watch?v=osUrbWk0h8k)
