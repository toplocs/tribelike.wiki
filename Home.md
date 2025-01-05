# TopLocs Demo

Demo: [toplocs.com](https://toplocs.com)

# Idea

> Find likeminded people and interact based on interests and locations
https://github.com/toplocs/tribelike/wiki/Project-Idea

## Relations

```
            Profile     Location    Interest

Profile     n:m         n:m         n:m  
            Rel:Friend  Sys:Created Sys:Created
                        Favorite    Into
                        Current     Doing
                        Been        Expert
                        Want to go  Learning
                        Curious     Curious
                        Watching    Watching
                        Value       Value
                        Supporting  Supporting
                        Limit       Limit
                                    Giving
                                    Receiving
                        Gov:Admin   Gov:Admin


Location                n:m         n:m
                        Rel:In      Cat:IsA

Interest                            n:m
                                    Rel:Parent / Child
                                    Cat:IsA / HasA
                                    Gov:Includes


Profile x Profile x Interest: (n:m:l) Gov:Trust
```