# Overview
We use quantization in embeddings to make them smaller. The reason this could be useful is to save money on storage and compute as they tend to be faster to query the smaller they are in size. 

There are a few different quantizaitons. Lets say we have an embedding of size 10 where each one is FP32. This means that we are in 1028. if you were to make it smaller you would quantize it. 

Method Bytes gmail