   var builder = new ContainerBuilder();
            builder.RegisterControllers(Assembly.GetExecutingAssembly());
            builder.RegisterAssemblyModules(Assembly.Load("P.Business"));
            builder.RegisterAssemblyModules(Assembly.Load("P.Entities"));
            builder.RegisterAssemblyModules(Assembly.Load("P.Repository"));