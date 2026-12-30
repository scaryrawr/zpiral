# zpiral

Multi-touch gesture tool. Based on [aerospace-swipe](https://github.com/acsandmann/aerospace-swipe), but with a configuration to run custom scripts.

Work in progress.

## Configuration

The configuration is a TOML file at `$XDG_CONFIG_HOME/zpiral/zpiral.toml` when `XDG_CONFIG_HOME` is set, and falls back to `~/.config/zpiral/zpiral.toml`.

It is an array of "events".

You register a script/command to be ran when a gesture is detected.

```blood
@derive(Copy, Eq, Show)
pub enum Gesture {
    SwipeUp,
    SwipeDown,
    SwipeLeft,
    SwipeRight
}

pub struct TouchEvent {
    /// Number of fingers required in the gesture
    pub num_fingers: u32,
    /// Gesture to trigger the command.
    pub gesture: Gesture,
    /// Command to run when the event is triggered.
    pub command: str,
    /// Minimum normalized finger size to be considered.
    pub finger_size_threshold: Option<f32>,
    /// The cooldown time in seconds for event to trigger again
    pub cooldown: Option<f64>
}

pub struct Config {
    pub events: Vec<TouchEvent>
}
```

### Aerospace Example

This is what I'm using for 3 finger swipe left/right to switch workspaces in [aerospace](https://github.com/nikitabobko/AeroSpace).

```toml
[[events]]
num_fingers = 3
gesture = 'SwipeLeft'
command = 'aerospace workspace --wrap-around next'

[[events]]
num_fingers = 3
gesture = 'SwipeRight'
command = 'aerospace workspace --wrap-around prev'
```

## Installation

```bash
brew install scaryrawr/formulae/zpiral
# After setting up your config file
brew services start zpiral
```

## Development

Requires [Blood](https://github.com/anomalyco/blood) 0.0.28.

```bash
blood pkg fetch
blood check
blood test
blood build
```

Hardware-dependent MultitouchSupport integration tests are opt-in:

```bash
ZPIRAL_HARDWARE_TESTS=1 blood test --tag hardware
```
