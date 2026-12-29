# Ground to Frontier

Ground to Frontier is a program for Windows and Linux that teaches advanced mathematics step by step. It begins with a refresher of school algebra and trigonometry, then logic, sets, maps and how a proof works, then vectors and matrices, and goes on to topology (the study of shape), lattices (regular grids of points, and also ways of putting things in order) and rings (systems in which you can add and multiply). The last lessons are about questions that are being worked on now.

It has 135 lessons with films, exercises and pieces that you can try out by hand. They stand on maps: the basics in the middle, and deeper maps that branch off from them. Many stops on the maps are still to be written. A narrator can read every section to you, in one of four voices. Most lessons on the basics maps are new. All lessons can be read aloud. The lessons from school algebra to calculus have their films and pieces, and the other new lessons get theirs later.

It used to be called Shape and Order. The address of this page still says so.

## Install
Take the file for your system from [this page](https://github.com/LordTaliesyn/shape-and-order-downloads/releases/tag/v1.0.71). The links at its top are the ones you need. The many other files are fetched by the program itself. If there is a newer version, the program brings itself up to date.

**Windows 10 or 11** (about 37 MB): download the file that begins with `GroundToFrontier-Setup` and open it. You do not need to be an administrator.

**Linux** (about 29 MB): download the file for your system. Then open a terminal and paste the two lines for it. They look in your Downloads folder, so change the first line if you saved the file somewhere else. If an older download of the program is still there, delete it first.

Fedora, the file that ends in `.rpm`:
```bash
cd ~/Downloads
sudo dnf install ./ground-to-frontier-*.rpm
```
openSUSE, the same `.rpm` file:
```bash
cd ~/Downloads
sudo zypper install --allow-unsigned-rpm ./ground-to-frontier-*.rpm
```
Debian, Ubuntu or Mint, the file that ends in `.deb`:
```bash
cd ~/Downloads
sudo apt install ./ground-to-frontier_*.deb
```

It needs a 64-bit Intel or AMD processor. The installers are not signed, so Windows may say that it does not know the publisher. Then choose "More info" and "Run anyway".

Then start it from the menu of your system, where it is called Ground to Frontier. If you have the old program, the new one takes its place, and your progress stays. A new installation first shows 49 lessons. The others appear once the program has fetched its update, which it does by itself, and you have opened it again.

## What it fetches later
- **Lessons.** A lesson fetches its films and narration when you open it for the first time, or with another narrator. That is usually about 3 MB. They stay on your computer, so the lesson then works without a network. Without a connection you can still read every lesson and do its exercises.
- **The rest of a category.** When a lesson has been open for a minute, the other lessons of its category follow in the background, with the narrator you have chosen. That is 4 to 80 MB for a category. Then all of it works without a network. You can turn that off under Settings, "Download the rest of a category".
- **Updates.** The program looks for a new version by itself. You can turn that off under Settings, "Update by itself". Lessons still fetch their films and narration then.

The program sends nothing about you or your progress. Lessons and updates come from GitHub, which sees your internet address and which files are asked for, as with every download.

## Something is wrong?
Please [report it](https://github.com/LordTaliesyn/shape-and-order-downloads/issues). You need a GitHub account, and everybody can read what you write there, so leave out anything private.

## May I pass it on?
You may use the program yourself, but please do not pass copies on. Send people to this page instead.
