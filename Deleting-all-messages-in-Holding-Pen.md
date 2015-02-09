    $ script/rails console
    > holding_pen = InfoRequest.find(1)
    > holding_pen.incoming_messages.each {|message| message.fully_destroy}
