# Play music and sounds like a pro 🎼
**To use sound features you need to add the namespace `ConsoleNexusEngine.Sound`**

First you need to load the sound from a file. If you have a file in the same directory as the .exe of you program you can do it like this.
```cs
NexusSound sound = new NexusSound(Path.Combine(Environment.CurrentDirectory, "cool_music.mp3"), NexusVolume.MaxValue);

// If you want to loop the sound you can do it like this
NexusSound loopedSound = new NexusSound(Path.Combine(Environment.CurrentDirectory, "cool_music.mp3"), NexusVolume.MaxValue, true);
```
Well done you have loaded the sound. Now you can do things like **playing**, **pausing**, **stopping**, **restarting** as well as **seeking**, **forwarding** and **rewinding**.
```cs
// Changing a sounds volume
sound.Volume = new NexusVolume(25);

// Playing a sound (won't do anything if already playing)
sound.Play();

// Get the current state of a sound
NexusPlayerState state = sound.State; // Possible states are NotStarted, Playing, Paused and Finished

// Pause a sound (won't do anything if not playing)
sound.Pause();

// Stop a sound (won't do anything if not started or already finished)
sound.Stop();

// Restart a sound (won't do anything if not started)
sound.Restart();

// Seek through a sound
sound.Forward(5); // Skips 5 seconds ahead
sound.Forward(TimeSpan.FromMinutes(1)); // Skips 1 minute ahead
sound.Rewind(5); // Jumps back 5 seconds
sound.Rewind(TimeSpan.FromMinutes(1)); // Jumps back 1 minute

sound.Seek(TimeSpan.FromMinutes(1.5)); // Jumps to 1:30min

// Dispose the sound when it's not needed anymore
sound.Dispose();
```