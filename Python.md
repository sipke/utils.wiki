## Generate random

`import string`

`import random`

`''.join([random.choice(string.ascii_letters + string.digits + string.punctuation) for n in xrange(12)])`


***
`In [55]:  ''.join([random.choice(string.ascii_letters + string.digits + string.punctuation) for n in xrange(12)])`

`Out[55]: '.F?3<:"INqD]'`
