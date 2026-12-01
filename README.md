# Mandelbrot Visualizer

This project is for creating videos of the mandlebrot set.

## Execution
Edit `batch_runner.c` to have your desired constants. Most important on top:
```
FOCAL_X -1.40116569029
    The x-coordinate to zoom in towards
DECAY_RATE .75
    The amount of zoom per frame, scaled proportianally to the last frame. Make this above 1 to have the video zoom out
N_IMGS 50
    The number of frames to generate
VIDEO_LENGTH 5 
    The numbers of seconds for the video to last. N_IMGS divided by this will be the framerate

DEFAULT_SCALE 4
    The first frame will cover [-this/2, this/2]. Keep at 4 to start at a picture of the whole set
DEFAULT_N_PROCS 1
    Number of processes to use if it is not passed in as an argument
```

If you haven't already,
```bash
sudo apt install ffmpeg
sudo apt install libjpeg-dev
```

Then, run the program
```bash
make
./mandel [-t <num_p>] [-p <num_t>]
```
where `<num_p>`/`<num_t>` is how many processes/threads to use respectively. The resulting video file will be named "mandel....mp4" with the framerate listed.

## Implementation Details
To run multiprocessing, the batch runner uses a semaphore to track the number of processes that need to be dispatched. The parent runs in a loop, pulling the semaphore and dispatching a child to compute one image. When the child finishes, it posts back to the semaphore so another can be dispatched in its place.

To run multithreading, the batch runner sends the number of threads to use inside each image request to `mandel.c`; `mandel.c` spawns the threads to each fill a horizontal slice of its image.

## Results
Increasing the number of processes approximately inversly scales the runtime, except minimal gains going past the number of processors on the CPU (14). The 20fps runs took over double to time on each # of processors despite being exactly double the amount of images.
![timeGraph](imgs/timeGraph.png)

**Time (seconds) to generate 50 images**

&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;
**Threads**
|               |    | 1       | 2      | 5      | 10     | 20     |
| ------------- | -- | ------- | ------ | ------ | ------ | ------ |
|               | 1  | 176.292 | 86.874 | 57.834 | 41.927 | 36.01  |
| **Processes** | 2  | 89.961  | 54.804 | 38.74  | 29.861 | 31.895 |
|               | 5  | 47.931  | 32.546 | 33.498 | 27.483 | 31.458 |
|               | 10 | 36.627  | 31.788 | 34.527 | 29.895 | 34.664 |
|               | 20 | 35.906  | 34.968 | 33.925 | 34.239 | 33.838 |

The best result was 29.861 seconds with 2 processes and 10 threads. Multi-threading seems to have faster performance, but it's held back by the implementation: when one thread finishes, nothing dispatches a replacement to keep the usage at 10 threads until the image is fully complete. This explains the cases where processors beat threads, like (5p, 1t: 47.9s) vs (1p, 5t: 57.8s). The first approach keeps 5 CPU cores running at all times by dispatching new processes, while the 2nd one has dead zones where less than 5 threads (thus cores) are running. In cases where the product exceeds 14 (cores on my laptop). The imperfect thread dispatching only really matters if the total running drops below 14 and a CPU core stops running, so the data points with more threads are faster because creating a thread is faster than creating a process.