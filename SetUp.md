# SetUp:
We'll guide you through the basic setup to use YAFM.

## Instructions:
1. Run `$ git clone https://github.com/santiagobassani96/YAFM.git`
2. Run `$ cd YAFM`
3. Open `settings.py` with the text editor of your choice.
4. Change the variable `SOURCE_FOLDER_PATH =` to the absolute path to your messy folder.
5. Change the variable `DESTINATION_FOLDER =` to the absolute path where you want to organised files to live.
    - You CAN'T specify the same path for `SOURCE_FOLDER_PATH` and `DESTINATION_FOLDER`.
    - `DESTINATION_FOLDER` should exist. The script won't create the folder.

6. Inside `YAFM` folder, run `chmod u+x start.sh` this command enables the file `start.sh` to be executed.
7. Run `$ ./start.sh`
8. Wait until you see the message `watching for any changes ...` printed on your terminal.
9. Now every time a change occurs to the source folder, the entire folder will be reorganised and send to the destination folder.

## Discalimers:
- YAFM currently supports file management, any nested folder won't be moved.
- YAFM needs both `SOURCE_FOLDER_PATH` and `DESTINATION_FOLDER` to exist. 