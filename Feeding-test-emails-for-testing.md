Two relevant scripts:

 * `handle-mail-replies` comes first and discards out of office and permanently failed addresses. Use:

        $ script/handle-mail-replies < /Users/David/Desktop/mail.txt

 * `mailin` does the actual processing of valid responses. Do:

        $ script/mailin < /Users/David/Desktop/mail.txt
 
    This will most probably fail because the processing includes sending an email message saying "Response received", which may very well not work in dev because the mail server is misconfigured or not found. At least that's what happened to me, but it didn't matter, because **the message still gets processed**.