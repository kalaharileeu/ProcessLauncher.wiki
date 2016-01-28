Welcome to the ProcessLauncher wiki!

The main process of the code is running a recursive, asynchronous function that launches windows processes. The processes that needs running are in listBox2. The recursive calls doe not stop until listBox2 is empty.
listBox2 gets populated from listBox1.
The Parameter class instance and Test objects gets constructed with XML deserialize. The XML file is deserialized at runtime.
This set the basis for dependency injection which implemented to a certain extend, but can still be improved.

The code report to a server about which tests is running and it send a email to a chosen account if a test is completed.

The are so functionally to intercept the IO from the command line and make decisions on the basis of the text. That functionality is commented out at this stage.

