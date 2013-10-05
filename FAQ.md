<b>Question : </b>Is <b>libssc</b> multithread ?

<b>Answer : </b>No. In itself <b>libssc</b> is not multithread. However it is multithread capable : the stream API actually provides means to parallelize all the algorithms. But since <b>libssc</b> is to be fully C99 compliant for portability reasons, no threading has been implemented in the library code itself.

