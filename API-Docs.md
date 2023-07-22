# Main Routes
- `/comments`
- `/classifications`
- `/classifications/:user_id`
- `/classifications/:user_group_id`

## /comments
The following are all allowable params for `/comments` (we also allow combinations of params in order for our users/clients to view more detailed responses depending on what they query). Callout examples and responses can be found [here](https://github.com/zooniverse/eras/wiki/API-Callout-Examples)
- `/comments` :  will return `total_count` of comments of all time
- `/comments?start_date=__&end_date=__` : returns `total_count` of comments between that date range (you can also query by just start_date or by just end_date)
- `/comments?period=day` : will return `total_count` of comments of all time and the breakdown of comment counts bucketed by the `period` (this breakdown lives in `data` attribute of response). 
  - `period` can either be: 
       - `day`
       - `week`
       - `month`
       - `year`
- `/comments?project_id=__`:  will return `total_count` of comments for given `project_id`/s. We can search by multiple projects. <br/>
(Eg. `/comments?project_id=1,2`. Note that `project_id`s are separated by ,.) <br/>
**NOTE:** that when searching by multiple projects, ERAS will not break up counts by project, but rather total it up. (Same thing with user_id/s for counting comments and workflow_id/s for counting classifications)
- `/comments?user_id=` :  will return total_count of comments for given user_id/s. Similar to ?project_id but with users.
-- NOTE: this callout by user_id does not require any authorizations. Reasoning behind this is that all comments are viewable in Talk anyway. Simpler implementation and I would expect not many people will be utilizing this callout as much as /classifications

## /classifications

## /classifications/:user_id

## /classifications/:user_group_id
