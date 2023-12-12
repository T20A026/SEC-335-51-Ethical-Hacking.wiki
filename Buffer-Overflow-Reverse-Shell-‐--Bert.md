

First Start Bert in Immunity debugger, make sure to hit the run button to start the program fully

![image](https://github.com/T20A026/SEC-335-51-Ethical-Hacking/assets/70958837/d76d19d4-e6bb-4f24-869a-e233cb4619ef)

Now see which port Bert is running on, I used procmon, and netstat for this:

![image](https://github.com/T20A026/SEC-335-51-Ethical-Hacking/assets/70958837/7603e185-7afa-45e3-8049-c0848e1d6531)


Now we can test access to Bert, using nc

![image](https://github.com/T20A026/SEC-335-51-Ethical-Hacking/assets/70958837/4d593368-0c67-4a04-8cc3-ee5ba353e2ed)

Now create a Fuzzer file, like the one below

![image](https://github.com/T20A026/SEC-335-51-Ethical-Hacking/assets/70958837/bef3597f-8945-4c07-b2a3-e3b8be637719)

When Running this fuzzer file, we can see the number of bytes used to make out pattern metasploit

![image](https://github.com/T20A026/SEC-335-51-Ethical-Hacking/assets/70958837/f6838566-c70b-4d2a-84c0-43b5d695f83e)

Now using that byte count, we can generate a msf pattern with the following command

```msf-pattern_create -l 5900```

Now we are going to edit our previous script as folows, with the full output of the msf-pattern

![image](https://github.com/T20A026/SEC-335-51-Ethical-Hacking/assets/70958837/021a4639-7c58-401c-9756-f5a8c6c18110)

Running this will get us a crash on the target server, and we will grab the EIP from immunity debugger

![image](https://github.com/T20A026/SEC-335-51-Ethical-Hacking/assets/70958837/62b399fa-0c28-4cd1-a984-23223ce2aef1)


Now we are going to use the new EIP in the following command

```msf-pattern_offset -l 5900 -q 67433467```

![image](https://github.com/T20A026/SEC-335-51-Ethical-Hacking/assets/70958837/0d37b14c-07bd-4e41-97d4-654a95e5cf9e)

Now run the mona command to move the working folder

![image](https://github.com/T20A026/SEC-335-51-Ethical-Hacking/assets/70958837/1b4a02ea-e836-47c0-8a17-5f965b36769a)

Now use mona to find a set place for our attack

![image](https://github.com/T20A026/SEC-335-51-Ethical-Hacking/assets/70958837/39f6201a-d45c-4da3-8f6b-399d05866f33)

Now we can use msfvenom to generate a nc reverse shell payload, and append its outputted payload and some other changes to our file

![image](https://github.com/T20A026/SEC-335-51-Ethical-Hacking/assets/70958837/59671d8d-c60d-4519-8b56-6b2e2b4efcc4)


![image](https://github.com/T20A026/SEC-335-51-Ethical-Hacking/assets/70958837/26dc03f5-7707-4b0d-9c6e-ab913a278cbd)

Now we have a NC reverse shell script, running this along side out script gets us access

![289381748-7e46c2a4-b523-408d-be27-831eb84ab685](https://github.com/T20A026/SEC-335-51-Ethical-Hacking/assets/70958837/2e01f3a1-9d98-4447-803b-6aca3c4bb26b)


