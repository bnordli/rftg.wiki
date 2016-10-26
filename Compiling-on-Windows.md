## Setup

1. Clone the git repository to a folder on your computer.
1. Download and install the Win32 GTK+ 2.x All-in-one bundle from [this location](http://www.gtk.org/download). ([Last known direct download](http://ftp.gnome.org/pub/gnome/binaries/win32/gtk+/2.24/gtk+-bundle_2.24.10-20120208_win32.zip).) If you install to any other location than C:\GTK, you need to change the GtkPath property in the [project file](../blob/master/build/win/rftg9.vcxproj).
1. If you want to build the installer, download and install the [Visual Studio Installer Projects](https://visualstudiogallery.msdn.microsoft.com/f1cc3f3e-c300-40a7-8797-c509fb8933b9) extension to Visual Studio.

## Building

1. Open the [solution file](../blob/master/build/win/rftg9.sln) in Microsoft Visual Studio.
1. Build.
1. Execute the [install script](../blob/master/build/win/install.bat) to copy the executable and all assets into one directory. Alternatively, just copy the compiled executable to a folder where the application was previously installed.
