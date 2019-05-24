using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApp1
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1.Generate Proxy Adding Service Reference 
            //int no; string TotalDays;

            ////creating the object of WCF service client       
            //ServiceReference1.Service1Client strGetData = new ServiceReference1.Service1Client();

            ////assigning the input values to the variables    
            //Console.WriteLine("Enter no");
            //no = int.Parse(Console.ReadLine());


            ////assigning the output value from service Response       
            //TotalDays = strGetData.GetData(no);

            //Console.Clear();
            //Console.WriteLine();
            ////assigning the output value to the lable to show user       
            //Console.WriteLine("You are Currently " + Convert.ToString(TotalDays) + " days old");
            //Console.ReadLine();

            // 2.Generate Proxy by implementing ClientBase<T> class
            //ProxyClass myclient;
            //myclient = new ProxyClass();

            //int  Id = 1;

            //Console.WriteLine("Value Entered= {0}", myclient.GetData( Id ));
            //Console.ReadLine();

            // 3.Generate Proxy by using SvcUtil.exe Tool
            Service1Client servclient = new Service1Client("BasicHttpBinding_IService1");
            int id = 2;
            
            Console.WriteLine(servclient.GetData(id));
            Console.ReadLine();

        }
    }
}
