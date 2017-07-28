Basic principles:

Project architecture dictates propagation of same data structures through all the application tiers, i.e. 
 - database entities have the same number of fields and the same names as the corresponding WCF DataContracts in business layer and the
 - WCF DataContracts in business layer (at the same time) have the same number of fields and the same names as DataDiscriminators in the WebApi layer

In other words, knowing database fields will help you to construct proper lambda expression

Lamda query basics:

Every lambda starts with parameter expression like "x=>" where "x" is parameter name.

Let say you are working with a parameter of the following type:
{
   Id as int,
   TimeStamp as DateTime,
   Description as string
}

So you can filter results by writing something like:
x=>x.Id == 12 && TimeStamp > "2016/01/01" && Description ~ "contains"

Another useful lambda that returns everything :
x=>true