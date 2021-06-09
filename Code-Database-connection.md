# Startup.cs
`services.AddDbContext<SeniorLibraryContext>(options =>
                options.UseMySql(
                    Configuration.GetConnectionString("SeniorLibraryContext")));`
 _The service is connected to MySQL by using "SeniorLibraryContext" which is defined in appsettings.json_
 _The settings of the web app (ex. Password filter options, Cookie are in the Startup.cs)

