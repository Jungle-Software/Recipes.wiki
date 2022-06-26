As this project is all about doing things 'the right way', we take our testing seriously. So seriously in fact, that the majority of the code base is dedicated to testing. This is because we have 3 different instances of automated tests to help ensure the quality of our work: 
- front-end unit testing
- back-end API testing
- end-to-end (e2e) testing

## Front-end unit testing
- `npm run test` (from the react container entrypoint)

For these, we use React's testing library (`from "@testing-library/react"`).
The purpose of these tests is to ensure that every component being rendered does so as intended. This means that given certain props (or in some cases none), the component renders the correct information. We must also ensure that certain functions are called when certain buttons are pressed etc.

#### Basic rendering
Testing presence of text on screen:
```
it('renders some text', async () => {
  const { findByText } = render(
    <MemoryRouter>
      <Temp />
    </MemoryRouter>
  );

  const titleElement = await findByText("Some text", { exact: false });
  expect(titleElement).toBeInTheDocument();
});
```
Notice that you can choose whether you want the text to be exact or simply contain some substring (exact is optional, so if you want the exact string you can just use `findByText` with 1 argument.

#### Button clicks/function calls
Testing running of a function/button click:
```
it("when button is clicked, call handleClick", async () => {
  const doTheThing = jest.fn()

  const { findByText } = render(
    <ComponentWithButton
      someProp={someProp}
      onChange={doTheThing}
    />
  );

  const button1 = await findByText("Test Recipe 1");
  fireEvent.click(recipeButton1);

  expect(doTheThing).toBeCalledTimes(1);
});
```

#### Mocking data 
Another important part of these tests is passing dummy data. Sometimes, you need to mock a request (on pages which make direct API calls), and others you simply need to mock objects.

- Request mocking:
```
const goodMock = {
  request: {
    query: ALL_THINGS_QUERY,
    variables: {},
  },
  result: {
    data: {
      allThings: [
        { id: 1, title: "Test Thing 1" },
        { id: 2, title: "Test Thing 2" },
      ],
    },
  },
};

const errorRequestMock = {
  request: {
    query: ALL_THINGS_QUERY,
    variables: {},
  },
  error: new Error(),
};

it("renders component page with good data", async () => {
  const { findByText } = render(
    <MockedProvider mocks={[goodMock]} addTypename={false}>
      <Component />
    </MockedProvider>
  );

  const title = await findByText("Somebody");
  expect(title).toBeInTheDocument();
});

it("renders dev error given a bad request", async () => {
  const { findByText } = render(
    <MockedProvider mocks={[errorRequestMock]} addTypename={false}>
      <Component />
    </MockedProvider>
  );

  const devErrorMessage = await findByText("fuck");
  expect(devErrorMessage).toBeInTheDocument();
});
```
I actually didn't provide all possible examples because the snippet is already getting long, but you get the idea that you can mock the entire request response as seen above.

- Basic object mocking:
```
const someList = [
  { id: 1, title: "Test Item 1" },
  { id: 2, title: "Test Item 2" },
];

it("given items, renders a list of buttons (one for each item)", async () => {
  const { findByText } = render(
    <Selector
      items={someList}
      someUnrelatedFunction={jest.fn()}
    />
  );

  const button1 = await findByText("Test Item 1");
  const button2 = await findByText("Test Item 2");

  expect(button1).toBeInTheDocument();
  expect(button2).toBeInTheDocument();
});
```
As you can see, in the event where the prop is a known type (in this case, a list of 'Item'), we can simply pass them directly as static variables for testing, just to make sure the component renders properly with the passed info!

## Back-end unit testing
- `python manage.py test` (from the django container entrypoint)

For these, we use snapshot testing for Django (`from snapshottest.django import TestCase`)
The purpose of these tests is to make sure our graphql endpoints are returning the proper response given any request. These should be located in a `tests` folder in the app being tested. In Django, the naming convention for tests is that the test suite file MUST start with 'test'. In our case, we have 2 different test suites for the GraphQL schemas (queries and mutations, named `test_queries` and `test_mutations`). 

Sometimes, you will need to create backend functions that are not directly part of GraphQL (like helpers or other utils). In this case, to create a new test suite, you can do so following Django's standard.

Snapshot testing is simple and powerful, but can also be useless if we are not careful. The idea is to run the given code and create a snapshot of the output. In the future, the test will not pass if the output of the function is not what has been previously stored in the snapshot. Snapshots are automatically managed by the library, and are created for the first time when a test is first run. In the event where you run a test for the first time and the output is wrong (often because the test itself was badly written), you can update the snapshot by running the test command with an extra `--snapshot-update` flag. ***Make sure the output of the snapshot is correct before pushing changes, otherwise the test will be useless!***

#### Basic schema testing
To test a schema, you can simply execute a request using the Graphene test client:
```
from graphene.test import Client

[...]

class YourModelQueryTestCase(TestCase):  
    def setUp(self):  
        self.client = Client(schema)  
        self.maxDiff = None  
        insert_data()  
  
    def test_all_objects(self):  
        response = self.client.execute("""  
            query {
	            allObjects {
		            id
			        title              
			    }           
			}        
		""")  
        self.assertMatchSnapshot(response)
```
Then, in the `snapshots` folder, make sure the new snapshot (`snap_<test suite name>`) matches the appropriate response for the given request.


#### Mocking data
As with all testing, we are not actually using production data and thus must create mock data for our tests. This is done in the `setUp` method of the test suite. To insert test data to the test database, simply run a function inside the `setUp` method that creates entries:

```
def insert_data():  
    YourModel.objects.create(  
        title="Test1",  
        description="My first test!""
    )
```

### Test coverage
I hope you are comfortable with the topics of this document, because without proper understanding of our testing workflow it will be difficult to contribute adequately to the project! This is due to the fact that we enforce a certain level of code coverage that tests should cover in order to pass the CI (continuous integration) pipeline. Fortunately, you can easily check your tests' code coverage by running the following:
- React (from react container root)
	- `npm run test:coverage`
- Django (from django container root)
	- `coverage run --source='.' manage.py test` 
	- `coverage report`
