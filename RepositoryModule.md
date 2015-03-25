using System.Data.Entity;
using Autofac;

namespace Project.Repository
{
    public class RepositoryModule:Module
    {
        protected override void Load(ContainerBuilder builder)
        {
            builder.RegisterAssemblyTypes(ThisAssembly).AsImplementedInterfaces();
            builder.Register(c => c.Resolve<ProjectContext>()).As<DbContext>().InstancePerRequest();
        }
    }
}
