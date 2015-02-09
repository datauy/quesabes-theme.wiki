    $ script/rails console
    > holding_pen = InfoRequest.find(1) # TODO: Try using InfoRequest.holding_pen_request instead
    > holding_pen.incoming_messages.each {|message| message.fully_destroy}
