To create your custom Prelaunch Check you need to do the following steps:

1. Add the dll into your c# project
2. create your Check-Class that inherits from `PreFlightTests.IPreFlightTest`
3. create a Get-Function that returns a new instace of your class and takes a string (LaunchSiterName) as parameter
4. register the Get function within this mod. 

Here is an example from Kerbal-Konstructs:

Step one should be obvious.

Step two:

        /// <summary>
        ///  Checks the size of non-Squad LaunchSites
        /// </summary>
        public class KKPrelaunchSizeCheck : PreFlightTests.IPreFlightTest
        {

            Vector3 shipSize;
            KKLaunchSite launchSite;

            bool allowLaunch = false;


            public KKPrelaunchSizeCheck(string launchSiteName)
            {
                if (HighLogic.LoadedScene == GameScenes.EDITOR)
                {
                    shipSize = ShipConstruction.CalculateCraftSize(EditorLogic.fetch.ship);
                    launchSite = LaunchSiteManager.GetLaunchSiteByName(launchSiteName);
                }
                else
                {
                    allowLaunch = true;
                }
            }

            public bool Test()
            {
                if (allowLaunch)
                {
                    return true;
                }

                if (launchSite == null)
                {
                    return true;
                }

                if (launchSite.isSquad)
                {
                    return true;
                }
                if (shipSize == Vector3.zero)
                {
                    return false;
                }

                bool retval = false;
                if (launchSite.LaunchSiteWidth == 0f || launchSite.LaunchSiteWidth > Math.Round(shipSize.x, 1))
                {
                    retval = true;
                }
                if (retval && (launchSite.LaunchSiteLength == 0f || (launchSite.LaunchSiteLength > Math.Round(shipSize.z, 1))))
                {
                    retval = true;
                }
                else
                {
                    retval = false;
                }
                if (retval && (launchSite.LaunchSiteHeight == 0f || (launchSite.LaunchSiteHeight > Math.Round(shipSize.y, 1))))
                {
                    retval = true;
                }
                else
                {
                    retval = false;
                }

                //Log.Normal("Ship dimensions: " + shipSize.ToString() );
                return retval;
            }

            public string GetWarningTitle()
            {
                return ("KK Launch Size Check");
            }


            public string GetWarningDescription()
            {
                return ("Max allowed size is " + launchSite.LaunchSiteWidth + "m x " + launchSite.LaunchSiteLength + "m x " + launchSite.LaunchSiteHeight + "\n"
                    + "Vessel size: " + Math.Round(shipSize.x, 1) + "m x " + Math.Round(shipSize.z, 1) + "m x " + Math.Round(shipSize.y, 1) + "m");
            }

            public string GetProceedOption()
            {
                return null;
            }

            public string GetAbortOption()
            {
                return "Craft is too big for: " + launchSite.LaunchSiteName;
            }
        }


Step Three:

        public static PreFlightTests.IPreFlightTest GetSizeCheck(string launchSiteName)
        {
            return new KKPrelaunchSizeCheck(launchSiteName);
        }

Step four:

         using CustomPreLaunchChecks;
          .
          .
          .
        void Awake()
        {
         CPLC.RegisterCheck(GetSizeCheck);
        }