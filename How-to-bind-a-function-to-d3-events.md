How to elegantly bind a reusable function to d3 events, while maintaining `this` to be the context of the event and `_this` to be the context of the tool. additional constants can be kept under `interact: function() {`

```
        someFunction: function() {

            //add interaction
            myD3selection
                .on("mousemove", this._interact().mousemove)
                .on("mouseout", this._interact().mouseout);

            someOtherD3selection
                .on("mousemove", this._interact().mousemove)
                .on("mouseout", this._interact().mouseout);
            
        },
    
        
        _interact: function() {
            var _this = this;
            
            return {
                mousemove: function (d, i) {
                    //stuff here
                    //d is the element in selection, i is index, this is mousemove context
                    //_this still works as the tool context!
                },
                mouseout: function (d, i) {
                    //stuff here
                }
        },
```