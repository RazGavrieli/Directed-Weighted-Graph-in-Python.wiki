## Performance

We'll begin by explaining the `createK()` function. 
It receives an Integer which it uses to multiply the amount of nodes in the created graph. 

We used this function to save graphs with different sizes of nodes, from 1k all the way to 1000k (1m). 
![createk](https://user-images.githubusercontent.com/90526270/147108041-69b55ace-6663-4d86-9a7b-60d62b62231a.png)

The graphs we use for performance tests are loaded and saved in the 'testData' directory. 

</br

![testdirectory](https://user-images.githubusercontent.com/90526270/147108340-670bb64b-d7c4-4fd5-b182-aa898d072bb7.png)

* Note that the 1m graph was too big to push to github, about 0.5GB.

### Performance of large graphs
- Loaded on a pc with 16GB of ram and an I7-7700HQ (mobile chip).
- Each node has <b> exactly </b> 10 out edges. 
- All the functions used to test <b>performance</b> are in 'performanceTests'. 
</br>
times are in MS

| N. of nodes | 1k | 10k | 100k | 1000k (1m) |
| ----------- | ---- | ----- | ------ |-------- |
| LOADING   |  41 |  452 |  4337 |    50212 |
| SAVING    |  100 |  1037 |  11154 |    105000 |
| SHORTESTPATH    | 16 |  210 |  2498 |    31598 |
| TSP (4 STOPS)    |  117 |  1883 | 19182 | 214211 |
| CENTER   |  15900 |  1886900 | timeout | timeout |
</br>

</br>


![chart](https://user-images.githubusercontent.com/90526270/147110881-5ed3d83e-59e8-4e75-af4e-9675f4bf66d5.png)

</br>
Output for running `tspPerformance()` in 1M graph: </br>

`finished in  214.21165776252747  | TSP Path:  ([4, 16381, 49720, 424498, 502888, 461733, 423495, 403513, 97141, 313, 194016, 460487, 650065, 62436, 265373, 858414, 165073, 983255, 495353, 436517, 888, 936736, 414386, 298875, 648611, 295823, 5], 34)  | On graph  1m`

Output for running center on a 10k graph (30 minutes):

![100kCenter](https://user-images.githubusercontent.com/90526270/147108786-dfb0d5b7-1978-4d06-b572-d20aabc58a36.png)

