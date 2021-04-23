**Two Goals of Filtering to Reduce Speckle and Appearance of Ghost Rings**

Increasing the number of cross-range stops will help reduce the speckle and certain filters gave a smoother resultant image of our targets.

Filters_SAR has some examples of these filters including mean, median, butterworth and adaptive median filters. All gave similar results in improving the resolution of the resultant image.

**Ghost Rings**

Experimentation with thresholding was done to eliminate the ghost rings in the resultant images. Ultimately, adaptive thresholding was used as the best method to eliminate the appearance of ghost rings and provide the best image possible along with the filters.

Other methods were experimented with such as applying a hamming window into the back-projection algorithm, but adaptive thresholding gave the best results.
