All endpoints inherit from baseResource (in epandda/base.py)
Any endpoint that uses Mongodb for its indices should inherit from mongoBasedResource (in epandda/mongo.py)

All endpoints should at the least implement two methods:

# process() executes a query and returns a result
# description() returns a documentation block for the endpoint