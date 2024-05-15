In order for the JavaScript front-end interface to interact with the PyGame system, there needs to be a kind of interface of data that is passed between the web server and the Python (back end) system. Below is an outline of what should be included in this data:

## Data Contents
This data captures the following information:
- the number of balls that are on the screen, with their color and position
- the number of paddles on the screen with their position and size
- the number of blocks on the screen with their position, color and status (alive or dead)

## JSON Structure

```JSON
{
    "game_data": {
        "balls": [
            {
                "color": "red",
                "position": {
                    "x": 0,
                    "y": 0
                }
            }
        ],
        "paddles": [
            {
                "position": {
                    "x": 0,
                    "y": 0
                },
                "size": {
                    "width": 0
                }
            }
        ],
        "blocks": [
            {
                "color": "red",
                "position": {
                    "x": 0,
                    "y": 0
                },
                "status": "alive"
            }
        ],
        "score": 0
    }
}
```

This data is what is going to be written and read from the python back-end to the web server, which will get passed to the front end (webpage interface)

## Implementation
This data will most likely be passed back and forth over WebSockets or potentially some other more lightweight system since based on this approach the data is going to have to be passed back and forth for every frame. We may have to think of a different way if performance becomes and issue.