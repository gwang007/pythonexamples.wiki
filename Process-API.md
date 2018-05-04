We can use Python to process API call results and convert the results in graphics.
The example demonstrates how to make simple API calls to query information about GitHub and then use Pygal to convert the results into SVG graphics.

# Define the API endpoint
We want to find the results of repositories written in Python with stars over 30000. In order to make valid API calls, we need to go through GitHub API documentation at https://developer.github.com/v3/search/#search-repositories.

We come up with the endpoint to perform the query:`https://api.github.com/search/repositories?q=language:python+stars:>30000&sort=stars`

You can use your web browser or API development application such as Postman to make the call and get response (JSON file) immediately. See screenshot below:
![](https://github.com/gwang007/pythonexamples/blob/master/process_api/api_result.jpg)

# Define a response object
We can use `requests` to pull information from the response. Requests is a Python HTTP library and you need to install it separately. 

`url = 'https://api.github.com/search/repositories?q=language:python+stars:>30000&sort=stars'`
`r = requests.get(url)`

# Query the object
Now we can use Python to query the object which is essentially a Python dictionary. 

# Visualize the result
We can use Pygal to visualise the result in graphics with different styles. The results are below:
![](https://github.com/gwang007/pythonexamples/blob/master/process_api/python_repos.svg)
![](https://github.com/gwang007/pythonexamples/blob/master/process_api/bar_descriptions.svg)

