using System;
using System.Collections.Generic;
using System.Linq;
using System.ServiceModel;
using System.Text;
using System.Threading.Tasks;
using ConsoleApp1.ServiceReference2;

namespace ConsoleApp1
{
     
    public class ProxyClass : ClientBase<IService1>, IService1
    {
        public string GetData(int Id)
        {
            return base.Channel.GetData(Id);
        }
        public Task<string> GetDataAsync(int Id)
        {
            return base.Channel.GetDataAsync(Id);
        }

    }
}
