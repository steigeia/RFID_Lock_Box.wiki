# Libraries

    #include <AddicoreRFID.h>
    #include <Wire.h>
    #include <RTClib.h>
    #include <SPI.h>
    #include <SD.h>
    #include <AESLib.h>
    #include <Servo.h>

All information about the libraries used can be found on the [Libraries page](https://github.com/steigeia/RFID_Lock_Box/wiki/Libraries).

# Constants

These are the constant that are used for the pins that connect to external chips.

    const int servoPin = 9;
    const int buttonPin = 8;
    const int chipSelectSD = 10;
    const int chipSelectRFID = 7;
    const int resetRFID = 3;

The constants for the log of who had entered (`saveFile`) and the user log (`userFile`).

    const char* saveFile = "dl.txt";
    const char* userFile = "ul.txt";

The key for the encryption is changeable but must stay as a 26 byte character array.

    const byte crypt_key[] = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15};

This is the standard key A for MIFARE 1k cards

    const byte std_keyA[] = {0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF};

These are the keys and access bit used for the RFID cards that are used for users

    const byte keyA[] = {0x00, 0x03, 0x04, 0x07, 0x08, 0x11};
    const byte keyB[] = {0x01, 0x02, 0x05, 0x06, 0x09, 0x10};
    const byte access_bits[] = {0x7F, 0x07, 0x88, 0x69};

Finally is the location of the user ID data (ID_addr) and the matching sector trailer address (key_addr)

    const byte key_addr = 7;
    const byte ID_addr = 4;

# State Machine

The state machine is broken up into 6 states: init_s, make_new_user, find_user, unlock, wait_1, and lock.

![](https://github.com/steigeia/RFID_Lock_Box/blob/master/Media/statediagram.PNG)

The `lock` and `unlock` states lock and unlock the servo respectively. The `init_s` state also unlocks the servo because it is possible for there to be no users in the system or an error and in those cases you want the system unlocked. The `make_new_user` is mostly made up of function calls to the RFID library. All the information about these function calls can be found on the [Libraries page](https://github.com/steigeia/RFID_Lock_Box/wiki/Libraries). The non-RFID section can be seen below.

    byte* cardID = getNewID();
    aes128_enc_single(crypt_key, cardID);
    makeUser(cardID);

`getNewID` returns a new 16 byte array which acts as the userID and is writen to the RFID card. The cardID is then encrypted by `aes128_enc_single(crypt_key, cardID)` then a new user is made with the encrypted cardID.

`find_user` starts in a similar way to `find_new_user` except that it uses the nonstandard key A. The differnces then increase from there which can be seen below.

    myRFID.AddicoreRFID_Read(ID_addr, ret);
    //encrypt the id
    aes128_enc_single(crypt_key, ret);
    char* uname=(char*)malloc(26*sizeof(char));
    if(findUser(ret, uname)){//check the encrypted id against the file of users
      //if the user exsits print their name, save it to the data log, and set the flag stat to MI_OK
      stat = MI_OK;
      Serial.println(uname);
      saveMessage(uname, (char*)saveFile, 25);//save out to SD card with date and time to file savefile
    }else{//if no user set stat to MI_ERR to indicate it
      stat = MI_ERR;
    }

`findUser(ret, uname)` checks if the encrypted ID from the RFID card is listed in the user file and puts the name, if any, in `uname`. If it is a user than log it in the `saveFile` and set stat to unlock the system, otherwise keep the sytem locked. What stat is equal to is important for `find_user` becuase it is used for determining state transitions as seen below.

    case find_user: //if stat == MI_OK then user is found and go to unlock
      if (stat == MI_OK) {
        state = unlock;
      } else {
        state = find_user;
      }

The rest of `stateMachine` is fairly simple and the comments explain it thoroughly.

# User File Interaction

## makeUser & numUsers

`makeUser(byte* userid)` is supposed to take in a userid and make a new user in `userFile`. There is a special case if there are no users in the system which can be see below.

    if (userIndex < 1) {
      userIndex = 0;
      sprintf(dataString, "Replace user# with your name. Your name should end here->|");
      dataFile.println(dataString);
    }

This makes a special first line that tells users where the name should end for when the change the user name in `userFile` from "user#" to an actual name.Next the user id is turned into a hex array and a dummy user name, "user#", is tagged onto the end. It is important to understand the every line printed to `userFile` must be the same length, currently 60 chars include new line characters, so that `numUsers()` can correctly find the number of users. If you do change the length of each line, then the 60 in the following line of code from `numUsers()` must be changed accordingly.

    int num = (dataFile.size() / 60) - 1;

## findUser

`findUser(byte* userid, char* userName)` also depends on the length of each line to work. This function takes in an encrypted `userid` and returns a name, if any, through `userName` as well as a Boolean for if a matching user is found. This function also need to turn the id to a hex string in order to compare it to the hex strings in the `userFile`. The function the loops through the users by first seeking to the beginning of the users hex id  by using the fact that each line is 60 chars.

    dataFile.seek(user * 60);
    isUser = 1;
    //read the user id hex by hex to compare it to userhex
    for (int i = 0; i < 32; i++) {
      if (dataFile.read() != userhex[i]) {
        isUser = 0;
        break;
      }
    }
    if (isUser) {
      free(userhex);
      //there is one space between the userid and the userName so call read() function to advance by one character skippinng the space
      dataFile.read();
      dataFile.read(userName, 25);
      dataFile.close();
      //make sure the last character is a 0 so that it is a proper string
      userName[25] = 0;
      Serial.println(userName);
      return 1;
    }

Then the id from the file and the id passed through the function are compared hex value by hex value. If all of the values match then a sing char is read because there is a space between the id and name. Finally the 25 char name is read and a null character is added to the end of the char array.

# Getting the Date and Time

    char* date() {
      DateTime t_now = rtc.now();//retrieves the current date and time from the real time clock
      char* date = (char*)malloc(30 * sizeof(char));
      //compile the date and time into a usable string
      sprintf(date, "%d/%d/%d %d:%d:%d\n", t_now.month(), t_now.day(), t_now.year(), t_now.hour(), t_now.minute(), t_now.second());
      return date;
    }

This function is used to get the current date and time from the Real Time Clock and return it in a string with the format month/day/year hour/minute/second.

# Saving to SD

    void saveMessage(char* str, char* fileName, byte len) {
      // make a string for assembling the data to log:
      char *dataString = (char*)malloc((len + 20 + 2) * sizeof(char));
      char *dateTime = date();
      sprintf(dataString, "%s\t%s", str, dateTime);//16 + 11 + 8
      Serial.println(dataString);

      // open the file. note that only one file can be open at a time,
      // so you have to close this one before opening another.
      File dataFile = SD.open("dl.txt", FILE_WRITE);
      // if the file is available, write to it:
      if (dataFile) {
        dataFile.println(dataString);
        dataFile.close();
      }
      // if the file isn't open, pop up an error:
      // some times an error will not come up even if there actually is an error
      else {
        Serial.println("error");
      }
    
      free(dataString);
      free(dateTime);
    }

The saveMessage function takes in `str` which should contain the data to be saved to the SD card with the date, `len` the length of `str`, and `fileName' which contains the name of the file to save to. First `dataString` is set to the data from `str` followed by a tab and the date and time from `date()`. Then the SD library attempts to open the file specified by `fileName` and, if successful, write `dataString` to a new line. If the file opening is not successful, nothing is written to the SD card and the function ends.
