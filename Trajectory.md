The trajectory information determines what picture sketchy will draw. Importantly, the trajectory does not include any knowledge of the image plane. All coordinates are two dimensional and taken with respect to the image plane (defined elsewhere and known to the controller). Each component (x and y) varies from 0 to 1, inclusive, representing the extents of the image plane.

Trajectories are precomputed and stored in JSON files. The important key is `sequence`, an array of objects, each with a `tool` and `points`. These objects are called `ToolPath`s. The `tool` names an integer tool position (a marker color) and `points` is an array of 2D coordinates to draw with the specified tool. Each 2D coordinate is a pair of space-separated floats (encoded in a string), like `"0.5 0.234"`.

The tool will be pressed to the drawing plane throughout the points specified in its `points` array. To lift the tool and jog to a new position, start a new `ToolPath` in the `sequence` array.

Here's an example that draws the border of the image plane, counterclockwise, starting at the lower-left corner, using a single continuous line:

    {
      "version": "1.0.0",
      "sequence": [
        {
          "tool": 0,
          "points": [
            "0 0",
            "1 0",
            "1 1",
            "0 1",
            "0 0"
          ]
        }
      ]
    }
