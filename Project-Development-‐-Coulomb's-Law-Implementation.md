## Project Setup
![](https://github.com/Virtual-Logic-Sdn-Bhd/Electric-Field-in-VR-Unity/blob/main/image/new.png)

1. Make sure to open a new project using the 3D template.
2. Create an empty object and rename it as 'Particle'. Create two spheres that will simulate the positive and negative charges inside the 'Particle'. Renamed the two spheres as 'PositiveCharge' and 'NegativeCharge' respectively. Attach both spheres with a script called `ChargedParticle.cs`. 
3. Create an empty object and rename it as 'Electric Field Creator'. Attach the object with a script called `ElectricFieldCreator.cs`. 
4. Attach an arrow prefab into the script in the 'Electric Field Creator'. Open the prefab and attach a script called `ArrowComponent.cs`.

***
## Scripts
### `ChargedParticle.cs`

This script will enable the user to assign the charge value and it will automatically assign a color depending on the sign of the charge. Positive charge will be green and negative charge will be red.
    
    public float charge = 1;

    private void Start()
    {
        UpdateColor();
    }
    public void UpdateColor()
    {
        Color color=charge>0? Color.green: Color.red;
        GetComponent<Renderer>().material.color = color;    
    }

### `ElectricFieldCreator.cs`

The script will do the calculation for the coulomb's law, then change the rotation and color of the arrow according to the strength of the electric field at the arrow due to the charges around it.

    public GameObject arrow;
    public Gradient colorGradient;
    public double MinFieldStrength { get; private set; } = double.MaxValue;
    public double MaxFieldStrength { get; private set; } = double.MinValue;

    private List<ChargedParticle> chargesList;
    private List<GameObject> arrowList;
    private GameObject arrowInstance;
    
    private static int xLength = 8;
    private static int zLength = 8;
    private static int yLength = 5;
    private static float xInitialPosition = 1f;
    private static float yInitialPosition = -1f;
    private static float zInitialPosition = 1f;
    private static GameObject _arrowEmpty;

    void Start()
    {
        chargesList = new List<ChargedParticle> (FindObjectsOfType<ChargedParticle>());
        arrowList = new List<GameObject> ();
        CreateField();
    }

    void Update()
    {
        UpdateArrowVector();
    }

    private void CreateField()
    {
        _arrowEmpty = new GameObject("Arrows");

        for (int x = 0; x < xLength; x++)
        {
            for (int y = 0; y < yLength; y++)
            {
                for (int z = 0; z < zLength; z++)
                {
                    Vector3 arrowPosition = new Vector3(xInitialPosition + 1.5f * x,
                        yInitialPosition + 1.5f * y, zInitialPosition + 1.5f * z);

                    arrowInstance = Instantiate(arrow);
                    arrowList.Add(arrowInstance);
                    arrowInstance.transform.position = arrowPosition;
                    UpdateArrowVector();
                    arrowInstance.transform.SetParent(_arrowEmpty.transform);
                                       
                }
            }
        }
        
    }

    private void UpdateArrowVector()
    {
        foreach(GameObject arrow in arrowList) 
        {
            Vector3 arrowPosition = arrow.transform.position;

            // Compute the x, y, z components of the E field here
            double eX = GetElectricFieldComponent('x', arrowPosition);
            double eY = GetElectricFieldComponent('y', arrowPosition);
            double eZ = GetElectricFieldComponent('z', arrowPosition);

            double fieldStrength = Math.Abs(eX) + Math.Abs(eY) + Math.Abs(eZ);

            if (fieldStrength > 0.85)
                fieldStrength = 0.85;
            else if (fieldStrength < 0.02)
                fieldStrength = 0.02;

            // Update min and max values
            if (fieldStrength < MinFieldStrength)
                MinFieldStrength = fieldStrength;

            if (fieldStrength > MaxFieldStrength)
                MaxFieldStrength = fieldStrength;

            //Debug.Log("Min: " + MinFieldStrength + "Max: " + MaxFieldStrength);

            // Compute size of the arrow
            arrow.transform.localScale = new Vector3((float)fieldStrength, 0.3f * (float)fieldStrength, 0.3f * (float)fieldStrength);

            // Rotate the arrow                    
            try
            {
                arrow.transform.rotation = Quaternion.FromToRotation(new Vector3(1f, 0f, 0f), new Vector3((float)eX, (float)eY, (float)eZ));
            }
            catch (Exception e)
            {
                Debug.LogException(e);
                Destroy(arrow);
                continue;
            }

            // assigning the e value for each axis
            arrow.GetComponent<ArrowComponents>().eX = eX;
            arrow.GetComponent<ArrowComponents>().eY = eY;
            arrow.GetComponent<ArrowComponents>().eZ = eZ;
            arrow.GetComponent<ArrowComponents>().fieldStrength = fieldStrength;

            // Change color based on normalized eSum
            ChangeColor(fieldStrength, arrow);
        }

        
    }

    private void ChangeColor(double eSum, GameObject arrow)
    {
        Color color = colorGradient.Evaluate((float)NormalizeESum(eSum));

        // Find all child renderers in the arrow object
        Renderer[] childRenderers = arrow.GetComponentsInChildren<Renderer>();

        foreach (Renderer childRenderer in childRenderers)
        {
            // Apply the color to each child renderer
            childRenderer.material.color = color;
        }
    }

    private double NormalizeESum(double eSum)
    {
        // Normalize eSum to a range between 0 and 1
        double normalizedESum = (eSum - MinFieldStrength) / (MaxFieldStrength - MinFieldStrength);
        //Debug.Log(normalizedESum);
        return Mathf.Clamp01((float)normalizedESum);
    }

    private double GetElectricFieldComponent(char direction, Vector3 arrowPosition)
    {
        double eSum = 0.0;

        foreach (ChargedParticle charge in chargesList)
        {
            double q = charge.charge;

            // get the arrow's position in each axis
            double xA = arrowPosition.x;
            double yA = arrowPosition.y;
            double zA = arrowPosition.z;

            // get the charge's position in each axis
            double xQ = charge.transform.position.x;
            double yQ = charge.transform.position.y;
            double zQ = charge.transform.position.z;

            if (Math.Abs(xA - xQ) < 0.0000001 &&
                Math.Abs(yA - yQ) < 0.0000001 &&
                Math.Abs(zA - zQ) < 0.0000001)
            {
                // Return a big number so that arrow is deleted afterwards for being too big.
                return 0.1 * Double.MaxValue;
            }

            double arrowPositionComponent = 0;
            double chargePositionComponent = 0;

            switch (direction)
            {
                case 'x':
                    arrowPositionComponent = xA;
                    chargePositionComponent = xQ;
                    break;
                case 'y':
                    arrowPositionComponent = yA;
                    chargePositionComponent = yQ;
                    break;
                case 'z':
                    arrowPositionComponent = zA;
                    chargePositionComponent = zQ;
                    break;

                default: break;
            }

            eSum += q * (arrowPositionComponent - chargePositionComponent) / Math.Pow(Math.Pow(xA - xQ, 2.0) + Math.Pow(yA - yQ, 2.0) + Math.Pow(zA - zQ, 2.0), 3.0 / 2.0);
        }
        //Debug.Log(eSum);
        return eSum;
    }

### `ArrowComponent.cs`

This script will store the value of the electric field in each axis of the arrow.

    public double eX;
    public double eY;
    public double eZ;
    public double fieldStrength;
 
***
> [!TIP]
> 1. If the FPS of your project is low, remove the `Debug.Log` from your scripts.
> 2. Avoid repeating the same lines of code, it is not a good practice in programming.
> 3. Learn about [Unity Profiler](https://youtu.be/GYiZ5Pt6pAM?si=bXXAdSiTygV719v_) to identify issues when facing low FPS.