### 6 November 2015

```
private List<BoardObject> getBoardObjectsInView(Ant ant)
{
	int box_min_x = ant.Coords.X - ant.ViewRange;
	int box_min_y = ant.Coords.Y - ant.ViewRange;
	int boxMaxX = ant.Coords.X + ant.ViewRange;
	int boxMaxY = ant.Coords.Y + ant.ViewRange;
	List<Coordinates> coordinatesInsideView = new List<Coordinates>();
	for(int x = box_min_x; x <= boxMaxX; x++)
	{
		for (int y = box_min_y; x <= boxMaxY; x++)
		{
			double abstand = Math.Sqrt((ant.Coords.X - x) ^ 2 + (ant.Coords.Y - y) ^ 2);
			if(abstand <= ant.ViewRange)
			{
				coordinatesInsideView.Add(new Coordinates(x, y));
			}
		}
	}
	List<BoardObject> result = new List<BoardObject>();
	foreach (Coordinates coords in coordinatesInsideView)
	{
		result.AddRange(getBoardObjectsForCoordinates(coords));
	}
	return result;
}

public List<BoardObject> BoardObjects  { get; set; } // dadrin waren alle boardobjects

private List<BoardObject> getBoardObjectsForCoordinates(Coordinates coords)
{
	List<BoardObject> results = new List<BoardObject>();
	foreach (BoardObject obj in BoardObjects)
	{
		if (obj.Coords.Equals(coords))
		{
			results.Add(obj);
		}
	}
	return results;
}

```


_________


### 16 Dezember 2015

```
private IDictionary<Coordinates, List<BoardObject>> coordsToObjects = new Dictionary<Coordinates, List<BoardObject>>();

public List<BoardObject> getBoardObjectsFromCoords(Coordinates coords)
{
	List<BoardObject> objsInCoords;
	if (!coordsToObjects.TryGetValue(coords, out objsInCoords))
	{
		objsInCoords = new List<BoardObject>();
	}
	return objsInCoords;
}

```

### 17 Dezember 2015

```
private List<AIBoardObject> getBoardObjectsInView(Ant ant)
{
	int boxMinX = ant.Coords.X - ant.ViewRange;
	int boxMinY = ant.Coords.Y - ant.ViewRange;
	int boxMaxX = ant.Coords.X + ant.ViewRange;
	int boxMaxY = ant.Coords.Y + ant.ViewRange;
	List<Coordinates> coordinatesInsideView = new List<Coordinates>();
	for (int x = boxMinX; x <= boxMaxX; x++)
	{
		for (int y = boxMinY; y <= boxMaxY; y++)
		{
			double abstand = Math.Pow(ant.Coords.X - x, 2) + Math.Pow(ant.Coords.Y - y, 2);
			if (abstand <= Math.Pow(ant.ViewRange, 2))
			{
				Coordinates c = new Coordinates(x, y);
				if (BoardObjects.isValidCoords(c))
				{
					coordinatesInsideView.Add(new Coordinates(x, y));
				}
			}
		}
	}
	List<BoardObject> result = new List<BoardObject>();
	foreach (Coordinates coords in coordinatesInsideView)
	{
		result.AddRange(BoardObjects.getBoardObjectsFromCoords(coords));
	}
	List<AIBoardObject> AIresult = converter.getAIObjects(result);
	return AIresult;
}

```

![](https://cloud.githubusercontent.com/assets/14895212/11866390/16354c9a-a4ab-11e5-926e-36665136f1b4.JPG)

_______


### 16 Feb 2016

#### Profiler

![](https://cloud.githubusercontent.com/assets/14895212/13075323/8d8aeb86-d4aa-11e5-8670-0aff3ee691b5.JPG)


```
private List<BoardObject>[,] boardObjectList;

public IList<BoardObject> getBoardObjectsFromCoords(Coordinates coords)
{
	List<BoardObject> objsInCoords = boardObjectList[coords.X, coords.Y];
	if(objsInCoords == null)
	{
		objsInCoords = new List<BoardObject>();
	}
	return objsInCoords;
}

```

![](https://cloud.githubusercontent.com/assets/14895212/13077868/c5f7c1e0-d4bb-11e5-974f-f8fd0c89a89f.JPG)


### 17 Feb

```
private BoardObject[,][] boardObjectList;
```

```
class CoordsInView
{
	public Coordinates[] circle {get;set;}

	public CoordsInView(int width, BoardObjects boardObjects)
	{
		this.boardObjects = boardObjects;
		Width = width;
		int boxMinX = 0 - Width;
		int boxMinY = 0 - Width;
		int boxMaxX = 0 + Width;
		int boxMaxY = 0 + Width;
		List<Coordinates> coordinatesInsideView = new List<Coordinates>();
		for (int x = boxMinX; x <= boxMaxX; x++)
		{
			for (int y = boxMinY; y <= boxMaxY; y++)
			{
				double abstand = Math.Pow(0 - x, 2) + Math.Pow(0 - y, 2);
				if (abstand <= Math.Pow(Width, 2))
				{
					coordinatesInsideView.Add(new Coordinates(x, y));
				}
			}
		}
		circle = coordinatesInsideView.ToArray();
	}
}
```

```
private BoardObject[] getBoardObjectsInView(Ant ant)
{
	BoardObject[] result = new BoardObject[0];
	Coordinates[] coords = getCoordsInView(ant.ViewRange).circle;
	for (int i = 0; i < coords.Length; i++)
	{
		Coordinates c = coords[i];
		Coordinates toAdd = new Coordinates(c.X + ant.Coords.X, c.Y + ant.Coords.Y);
		if (BoardObjects.isValidCoords(toAdd))
		{
			BoardObject[] boardobjectsformcoords = BoardObjects.getBoardObjectsFromCoords(toAdd);
			if (boardobjectsformcoords.Length != 0)
			{
				merge(ref result, boardobjectsformcoords);
			}
		}
	}

	return result;
}
```

### 19 Feb

- Multimedia timer

10 ticks per second bei 1000 ticks alles supi

_______


### 21 Feb

Super Idee nun 40 Ticks per second

_______


### 4 April

![](https://cloud.githubusercontent.com/assets/14895212/14255519/aadb166a-fa94-11e5-96da-a6604973d6c9.png)

![](https://cloud.githubusercontent.com/assets/14895212/14255656/5cfb948c-fa95-11e5-9377-cbe15e56184f.jpg)

```
class CircleCalculator {
	private const int MAX_VIEWRANGE = 20;

	private static Coordinates[][] calculatedPartCircles = new Coordinates[MAX_VIEWRANGE + 1][];

	/// <summary>
	/// Gibt den Teilkreis von der Viewrange zurück
	/// </summary>
	/// <param name="viewRange">Die Sichtweite</param>
	/// <returns>Koordinaten von einem Virtelkreis</returns>
	public static Coordinates[] calculatePartCircle(int viewRange) {
		Coordinates[] partCircle = calculatedPartCircles[viewRange];
		if(partCircle == null) {
			partCircle = calculate(viewRange);
			calculatedPartCircles[viewRange] = partCircle;
		}
		return partCircle;
	}

	private static Coordinates[] calculate(int viewRange) {
		// this generates the upper left quarter from the circle
		// for generating the whole circle add the viewrange to boxMaxX and boxMaxY
		int boxMinX = 0 - viewRange;
		int boxMinY = 0 - viewRange;
		int boxMaxX = 0;
		int boxMaxY = 0;
		List<Coordinates> coordinatesInsideView = new List<Coordinates>();
		for (int x = boxMinX;x <= boxMaxX;x++) {
			for (int y = boxMinY;y <= boxMaxY;y++) {
				double abstand = Math.Pow(0 - x, 2) + Math.Pow(0 - y, 2);
				if (abstand <= Math.Pow(viewRange, 2)) {
					coordinatesInsideView.Add(new Coordinates(x, y));
				}
			}
		}
		return coordinatesInsideView.ToArray();
	}
}
```


```
private BoardObject[] getBoardObjectsInView(Coordinates antCoords, int viewRange) {
	BoardObject[] result = new BoardObject[0];
	Coordinates[] coords = CircleCalculator.calculatePartCircle(viewRange);
	for (int i = 0;i < coords.Length;i++) {
		addBoardObjectsToArrayForPartCoordinates(coords[i], antCoords, viewRange, ref result);
	}

	return result;
}

private void addBoardObjectsToArrayForPartCoordinates(Coordinates coords, Coordinates current, int viewrange, ref BoardObject[] result) {
	int x1 = coords.X;
	int x2 = Math.Abs(x1);

	int y1 = coords.Y;
	int y2 = Math.Abs(y1);

	viewrange++;
	if (coords.X == 0 && coords.Y == 0) {
		mergeWithoutAnt(x1 + current.X, y1 + current.Y, ref result); // middle
		return;
	}
	merge(x1 + current.X, y1 + current.Y, ref result); // upper left
	if (coords.X == 0) {
		merge(current.X, y2 + current.Y, ref result); // middle horizontal
		return;
	}
	if (coords.Y == 0) {
		merge(x2 + current.X, current.Y, ref result); // middle vertical
		return;
	}
	merge(x2 + current.X, y1 + current.Y, ref result); // upper right
	merge(x1 + current.X, y2 + current.Y, ref result); // lower left
	merge(x2 + current.X, y2 + current.Y, ref result); // lower right
}
```

--> 2000 Ticks in 50 sekunden <--