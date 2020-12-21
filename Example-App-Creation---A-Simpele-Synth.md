In this tutorial we'll create a very simple audio synthesiser application from scratch.


# Step 1 - Create a new rust project

Start by creating a new rust binary project:
```
cargo new --bin audio_synth
```

In the generated `Cargo.toml` file, add the following dependencies:

```
[dependencies]
cpal = "0.13.1"
anyhow = "1.0.36"
tuix = {git= "https://github.com/geom3trik/tuix"}
crossbeam-channel = "0.5.0"
```

We'll be using cpal for the audio generation and crossbeam-channel for communicating between out main thread and the audio thread that we'll be creating.

# Step 2 - Create a simple tuix application

To start with we'll just create an empty window application using tuix with the following code in our `mian.rs` file: 

```Rust

```

# Step 3 - Generating some sound

Before we populate our window with widgets, let's first write the code that will generate some sound.

First we need to create a channel that we can use to communicate between our main thread, where oiur GUI lives, and the audio thread, where the sound generating code will go. For this we'll use a bounded crossbeam_channel with the following line of code, to be placed at the beginning of our `main` function:

```Rust
let (command_sender, command_receiver) = crossbeam_channel::bounded(1024);
```

Next we'll start a new thread for the audio generation, get the default host and output device from cpal, and then call a `run` function that will generate the audio, which we'll write next.

```Rust
thread::spawn(move || {

    let host = cpal::default_host();

    let device = host
        .default_output_device()
        .expect("failed to find a default output device");

    let config = device.default_output_config().unwrap();

    match config.sample_format() {
        cpal::SampleFormat::F32 => {
            run::<f32>(&device, &config.into(), command_receiver.clone()).unwrap();
        }

        cpal::SampleFormat::I16 => {
            run::<i16>(&device, &config.into(), command_receiver.clone()).unwrap();
        }
            
        cpal::SampleFormat::U16 => {
            run::<u16>(&device, &config.into(), command_receiver.clone()).unwrap();
        }
            
            
        }
    });
```
Because we don't know what sample format the default output config will give to us, we need to match on the sample format and make our `run` function generic over the sample type.

Now we'll write that `run` function which will build an output stream and play the audio:

```Rust
fn run<T>(device: &cpal::Device, config: &cpal::StreamConfig, command_receiver: crossbeam_channel::Receiver<Message>) -> Result<(), anyhow::Error>
where
    T: cpal::Sample,
{

    // Get the sample rate and channels number from the config
    let sample_rate = config.sample_rate.0 as f32;
    let channels = config.channels as usize;

    let err_fn = |err| eprintln!("an error occurred on stream: {}", err);
    
    // Define some variables we need for a simple oscillator
    let mut phi = 0.0;
    let mut frequency = 440.0
    
    // Build an output stream
    let stream = device.build_output_stream(
        config,
        move |data: &mut [T], _: &cpal::OutputCallbackInfo| {
            for frame in data.chunks_mut(channels) {
                
                // This creates a 'phase clock' which varies between 0.0 and 1.0 with a rate of frequency
                phi = (phi1 + (frequency / sample_rate)).fract();

                let make_noise = |phi| {}
                
                // Convert the make_noise output into a sample
                let value: T = cpal::Sample::from::<f32>(&make_noise(phi));

                
                for sample in frame.iter_mut() {
                    *sample = value;
                }

            }

        },
        err_fn,
    )?;

    // Play the stream
    stream.play()?;
    
    // Park the thread so out noise plays continuously until the app is closed
    std::thread::park();

    Ok(())
}
```

If we run our app now with `cargo run`, a window should appear and you should hear a tone played continuously until we close the window.

# Step 4 - Creating the control widget

