# CLITimetable

Type `tt` to see your weekly class schedule in the terminal. The color-coded grid shows classes and breaks from 09:00 to 18:00. A scrolling banner shows your local time and the next class and room, while the grid highlights today and marks your current time slot.

## Get started

You need Python 3.8 or later. There are no third-party Python dependencies.

```sh
git clone https://github.com/Ben-Grogan/CLITimetable.git
cd CLITimetable
cp timetable.example.csv timetable.csv
./tt
```

To run `tt` from any directory, link it into a directory on your PATH.

```sh
mkdir -p ~/.local/bin
ln -s "$PWD/tt" ~/.local/bin/tt
```

If your shell can't find `tt`, add `export PATH="$HOME/.local/bin:$PATH"` to your shell's startup file and open a new terminal.

## Customize your schedule

Edit `timetable.csv`, using one row per class. Use full weekday names and 24-hour times in `HH:MM` format. Leave the location field empty if needed, and double-quote fields that contain commas.

```csv
day,start,end,subject,location
Monday,09:00,10:00,CS320,Room A
Wednesday,14:00,16:00,CS357,Lab B
```

## Terminal controls

- **Ctrl+C** returns to your prompt.
- `tt --static` prints the full grid once.
- `NO_COLOR=1 tt` disables color.

## License

[MIT](LICENSE)
