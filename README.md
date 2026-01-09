# Women Safety Application

A comprehensive Python-based Women Safety application that provides multiple safety features including alarm generation, location tracking, hand gesture recognition, SOS alerts, and video call simulation.

## Features

### 1. **Alarm Tone Generator** (`audio.py`)
Generates a loud, shrill alarm tone (2000 Hz) for 30 seconds that can be used as a distress signal.
- Generates a high-frequency tone (2000 Hz)
- Duration: 30 seconds
- Exports the tone as `shrill_tone.wav`

### 2. **SOS Alert System** (`audio2.py`)
Triggers an alarm sound when the user inputs "sos" as a distress signal.
- Accepts user input
- Plays a looping sound when "sos" is detected
- Allows user to stop the alarm by typing "yes"

**Note:** Update the sound file path in line 9 before using this module.

### 3. **Geolocation Services** (`geolocation.py`)
Provides location services with two modes:
- **Mode 1:** Get coordinates by entering a place name
- **Mode 2:** Automatically detect current location using IP address
- Automatically opens the location in Google Maps

### 4. **Hand Gesture Recognition** (`h1.py`)
Uses MediaPipe for real-time hand gesture recognition to detect a specific safety gesture.
- Detects when thumb is folded and other fingers are extended
- Displays "Women is Unsafe!" alert on video feed when gesture is detected
- Uses webcam for real-time detection

### 5. **Location Finder** (`location.py`)
Finds and displays coordinates for a specific area within a city.
- Prompts for city name and area name
- Retrieves latitude and longitude coordinates
- Opens the location in Google Maps

### 6. **Video Call Simulation** (`video.py`)
Plays a simulated video call to provide a sense of security.
- Prompts user to confirm playing the video
- Plays a video call simulation from `video/video_call.mp4`

## Installation

### Prerequisites
- Python 3.6 or higher
- Webcam (for hand gesture recognition)

### Required Dependencies

Install the required packages using pip:

```bash
pip install pydub pygame requests geopy opencv-python mediapipe moviepy
```

**Note:** 
- `pydub` requires `ffmpeg` for audio processing. Install it separately:
  - **Windows:** Download from [ffmpeg.org](https://ffmpeg.org/download.html)
  - **Mac:** `brew install ffmpeg`
  - **Linux:** `sudo apt-get install ffmpeg`

### Dependencies Breakdown
- `pydub` - Audio generation and manipulation
- `pygame` - Sound playback
- `requests` - HTTP requests for IP geolocation
- `geopy` - Geocoding services
- `opencv-python` - Computer vision and video processing
- `mediapipe` - Hand tracking and gesture recognition
- `moviepy` - Video file handling

## Usage

### Generate Alarm Tone
```bash
python audio.py
```
This will generate `shrill_tone.wav` in the current directory.

### Activate SOS Alert
```bash
python audio2.py
```
Type "sos" when prompted to trigger the alarm. Type "yes" to stop.

### Use Geolocation Services
```bash
python geolocation.py
```
Choose option 1 to enter a place name, or option 2 to use your current location.

### Start Hand Gesture Recognition
```bash
python h1.py
```
Position your hand in front of the webcam with thumb folded and fingers extended to trigger the safety alert. Press 'q' to quit.

### Find Location Coordinates
```bash
python location.py
```
Enter the city name and area name when prompted.

### Play Video Call Simulation
```bash
python video.py
```
Type "yes" when prompted to play the video call simulation.

## Project Structure

```
Women-Safety1/
├── audio.py              # Alarm tone generator
├── audio2.py             # SOS alert system
├── geolocation.py        # IP-based and place-based geolocation
├── h1.py                 # Hand gesture recognition
├── location.py           # Location finder for city/area
├── video.py              # Video call simulation
├── shrill_tone.wav       # Generated alarm tone (created by audio.py)
└── README.md             # This file
```

## Important Notes

1. **audio2.py**: Update the sound file path in line 9 to point to your alarm sound file (e.g., `shrill_tone.wav`).

2. **video.py**: Ensure that the video file exists at `video/video_call.mp4` before running this script.

3. **h1.py**: Requires a working webcam. Make sure your camera is not being used by another application.

4. **Privacy**: The geolocation module uses IP-based location detection, which provides approximate location based on your IP address.

## Safety Features Summary

- ✅ Loud alarm generation for attracting attention
- ✅ SOS trigger system with sound alerts
- ✅ Location tracking and sharing via Google Maps
- ✅ Hand gesture recognition for discrete distress signaling
- ✅ Video call simulation for deterrence

## Future Enhancements

Potential improvements for this application:
- Integration of all features into a single unified interface
- SMS/Email alert system with location sharing
- Emergency contact list functionality
- Background service to run continuously
- Mobile app version

## License

This project is open source and available for educational and safety purposes.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
