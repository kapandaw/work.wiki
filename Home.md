using System;
using System.Collections.Generic;
using System.Linq;
using System.Linq.Expressions;
using System.Reflection;
using System.Text;
using System.Threading.Tasks;
using ExpressionEvaluator;
using ExpressionEvaluator.Parser;
using ExpressionEvaluator.Parser.Expressions;
using System.Text.RegularExpressions;


namespace WorkTasks
{
    class Program
    {
        static void Main(string[] args)
        {
            

            var action = new EventAction();
            var result = action.ExpresionEngine.Eval();
            Console.WriteLine(result);  // displays 3
            Console.ReadLine();
        }





        public class PropertyChangengedBase
        {
            public void NotifyOfPropertyChanged(Func<object> property) { }
            public void Refresh() { }
        }
        public class BindableCollection<T> : List<T> where T : class { }
        public class BaseSmartCollection<T> where T : class { }
        public class ModelSmartCollection<T> : BaseSmartCollection<T> where T : Model { }
        public class DefaultSmartCollection<T> : BaseSmartCollection<T> where T : PropertyChangengedBase { }
        public class ModelDefinition 
        {
            public string FullName { get; set; }
            public string ShortName { get; set; }
            public string Icon { get; set; }
        }
        public class Model :PropertyChangengedBase {

            public Model()
            {
                DynProps = new BindableCollection<object>();
            }

            public int Id { get; set; }
            public string BusinessName { get; set; }
            public ModelDefinition Definition { get; set; }

            public override string ToString()
            {
                return BusinessName + " №" + Id;
            }

            public BindableCollection<object> DynProps { get; set; }
            public object[] Props { get { return DynProps.ToArray(); } }
        }

        public class Transactor : Model
        {
            public string OuterId { get; set; }
            public string InnerId { get; set; }
            public string SysId { get; set; }

            public ModelSmartCollection<Agreement> Agreements { get; set; }
        }

        public class Agreement : Model
        {
            public string OuterId { get; set; }
            public string InnerId { get; set; }
            public string SysId { get; set; }

            public ModelSmartCollection<Sanction> Sanctions { get; set; }
            public ModelSmartCollection<Obligation> Obligations { get; set; }
            public ModelSmartCollection<Scheduler> Schedulers { get; set; }
        }

        public class Scheduler: Model 
        {
            public ModelSmartCollection<SchedulerItem> SchedulerItems { get; set; }
        }

        public class SchedulerItem : Model 
        {




            public ModelSmartCollection<EventAction> EventActions { get; set; }
        }

        public class EventAction : Model 
        {
            public EventAction()
            {
                DynProps.Add(true);
                DynProps.Add(51);
                DynProps.Add(-5);
                DynProps.Add("Выполнено");

                Expression = "Props[1] + Props[2]";
                //Expression = Rege
                //Expression = "2*1002";
                var registry = new TypeRegistry();
                registry.RegisterSymbol("Props", DynProps.ToArray());
                ExpresionEngine = new CompiledExpression(Expression) { TypeRegistry = registry };
                
            }

            
            
            public bool IsRequired { get; set; }
            public bool IsDone { get; set; }
            public string Expression { get; set; }
            public CompiledExpression ExpresionEngine { get; set; }
        }

        public class Obligation : Model 
        {
            public Obligation()
            {
                Plan = new Scheduler();
            }

            public string OuterId { get; set; }
            public string InnerId { get; set; }
            public string SysId { get; set; }

            public Transactor Owner { get; set; }
            public Transactor Obligator { get; set; }

            public Model Parent { get; set; }
            public Scheduler Plan { get; set; }
            
        }

        public class Sanction : Model 
        {
            public string OuterId { get; set; }
            public string InnerId { get; set; }
            public string SysId { get; set; }

            public string Context { get; set; }
            public BindableCollection<string> Obligationes { get; set; }
            

        }

        public class Condition
        {
            
        }
    }
}
