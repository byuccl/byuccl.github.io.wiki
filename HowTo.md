## Adding new students
 
1. Edit the [_data/students.yaml](https://github.com/byuccl/byuccl.github.io/blob/master/_data/students.yaml) file.

Each student should have a name and image:

```yaml
  - name: Andrew Keller
    image: andrew_keller.jpg
```

The spacing is important.  Make sure it matches the other students.  The ordering doesn't matter, the students will be sorted by name.

2. Upload the student's image to the [images/students](https://github.com/byuccl/byuccl.github.io/tree/master/images/students) folder.

## Adding new news

1. Edit the [_data/news.yaml](https://github.com/byuccl/byuccl.github.io/blob/master/_data/news.yaml) file.

Each event should be formatted as follows.  The spacing is important, make sure it is exactly as shown.  The ordering of event's doesn't matter, they will be sorted by date.  

```yaml
- event_name: LANSCE Radiation Testing
  date: 2019-10-1
  description: >
    Students from the CCL travelled to LANSCE...
  images: 
    - news_2019/lansce1.jpg 
    - news_2019/lansce3.jpg 
    - news_2019/lansce2.jpg
```

The date must be in YYYY-MM-DD format.  The `day` is not shown on the page, so it doesn't matter, although you can use it to sort events within the same month.

Each event needs an `event_name` and `date`.  The `description` and `images` are optional.  If you include images, it looks best with 2 or 3.

The news page is configured to only show the 10 most recent events.

2. Upload the images to the [images/news_<year>](https://github.com/byuccl/byuccl.github.io/tree/master/images/news_2019) folder.

## Checking that the website works