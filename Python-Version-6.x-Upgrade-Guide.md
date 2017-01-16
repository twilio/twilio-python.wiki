This is an upgrade guide for moving from 5.x to 6.x versions of the `twilio-python` helper library.

**Note: twilio-python 6.x only supports Python 2.7+**

## Import
In `twilio-python` 5.x, you would import clients like this:

```python
from twilio.rest import TwilioRestClient
from twilio.rest import TwilioLookupsClient
from twilio.rest import TwilioTaskRouterClient
...
```

Now, in 6.x, there is only 1 object you need to import:

```python
from twilio.rest import Client
```

You can initialize it just as you did `TwilioRestClient` before:

```python
from twilio.rest import Client

client = Client('ACxxx', 'AUTHTOKEN')
```

## Accessing Resources
```python
# Old
call = client.account.calls('CA123xxx')

# New
call = client.api.v2010.account.calls('CA123xxx').fetch()
## OR
call = client.account.calls('CA123xxx').fetch()
```

The new library makes Twilio API subdomains (Lookups, Conversations, Monitor, etc.) first-class citizens. You can now also pin your interactions to the Twilio API to specific versions of that API (so here, `.v2010.` ensures we always talk to the 2010-04-01 version of the API). This allows you to migrate portions of your code to future versions independently without having to do a full upgrade when you update the library.

You'll also notice you have to call `fetch` at the end to get the actual instance of a `Call`. This is because `.calls('CAxxx')` returns a "Context", which we can then `fetch` to retrieve an "Instance", with all of it's properties attached. This allows for better network efficiency and makes it more clear when the library is actually performing HTTP interactions.

```python
> workspace = client.taskrouter.workspaces('WSxxx')
#=> <WorkspaceContext ...>
> workspace.fetch()
#=> <WorkspaceInstance status='active'...>
```

### Phone Numbers endpoints
In 5.x, `IncomingPhoneNumbers` and `AvailablePhoneNumbers` were rolled into one resource:

```python
# Old
numbers = client.account.phone_numbers.search(country_code='US', type='Local', area_code='415')
if numbers:
  new_number = client.account.phone_numbers.create(phone_number=numbers[0].phone_number)
  print('Bought {}!.format(new_number.phone_number))
```

In 6.x, we split the two endpoints so that they were consistent with the rest of the endpoints and so that it is more clear what endpoints of the Twilio API you are actually interacting with at any given time:

```python
numbers = client.api.account.available_phone_numbers('US').local.read(area_code='415')
if numbers:
  new_number = client.account.incoming_phone_numbers.create(phone_number=numbers[0].phone_number)
  print('Bought {}!.format(new_number.phone_number))
```

## Listing Resources
There are now 2 ways to get a list of resources: `read` and `stream`.
- `read` does exactly what `list` used to: it returns an `Array` that contains the Instances of resources.
```ruby
> client.api.account.messages.read
#=> [#<MessageInstance ..>, #<MessageInstance ..>, ...]
```
- `stream` returns a `generator`, it efficiently pages the list of resources for you and will yield `limit` amount of instances (or every resource in the entire list, if no `limit` is set).

```python
> for message in client.api.account.messages.stream(limit=5)
> .. print(message.sid)
MS111xxx
MS222xxx
MS333xxx
MS444xxx
MS555xxx
```

### Paging
The library now automatically handles paging for you! In both `list` and `stream`, you can specify the amount of instances you want to grab (`limit`), the maximum size you want each page fetch to be (`page_size`), and the maximum amount of pages to fetch (`page_limit`). The library will then handle the rest for you (as efficiently as possible)!

```python
for number in client.api.account.incoming_phone_numbers.stream(limit=3000, page_size=100)
  print(number.phone_number)
```

```python
> len(client.conversations.completed.read(page_size=100, page_limit=10))
#=> 1000
```

## Proper Types
`twilio-python` resources now serialize/deserialize appropriate types. For example, in 5.x, a date would be represented as a `string`, leaving it up to you to serialize/deserialize strings into usable types. In 6.x, we deal with `DateTime` objects:

```python
# Old
feedback = client.account.calls.feedback_summary.create(start_date='2016-01-01', end_date='2016-01-05')
feedback.start_date  #=> "2016-01-01"
```

```python
# New
feedback = client.api.account.calls.feedback_summary.create(start_date=DateTime(2016, 1, 1),
                                                            end_date=DateTime(2016, 1, 5))
feedback.start_date  #=> #<DateTime 2016-01-01 ..>
```

## Configurable HTTP Client
You can now plug your own HTTP client into the `Twilio` client! Just make a wrapper that conforms to the [HttpClient Interface](https://twilio.github.io/twilio-php/class-Twilio.Http.Client.html). Then, pass an initialized object into the `Twilio` object:

```python
custom_client = MyCustomClient()
client = Twilio('ACxxx', 'AUTHTOKEN', http_client=custom_client)
```