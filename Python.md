## Generate random

import string

import random

''.join([random.choice(string.ascii_letters + string.digits + string.punctuation) for n in xrange(12)])