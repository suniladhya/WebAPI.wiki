<table class="table table-bordered">
            <thead>
                <tr>
                    <th class="w-50">
                        Web API Controller
                    </th>
                    <th class="w-50">
                        MVC Controller
                    </th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Derives from System.Web.Http.ApiController class
                    </td>
                    <td>Derives from System.Web.Mvc.Controller class.
                    </td>
                </tr>
                <tr>
                    <td>Method name must start with Http verbs otherwise apply http verbs attribute. 
                    </td>
                    <td>Must apply appropriate Http verbs attribute.
                    </td>
                </tr>
                <tr>
                    <td>Specialized in returning data.
                    </td>
                    <td>Specialized in rendering view.
                    </td>
                </tr>
                <tr>
                    <td>Return data automatically formatted based on Accept-Type header attribute. Default to json or xml.
                    </td>
                    <td>Returns ActionResult or any derived type.
                    </td>
                </tr>
                <tr>
                    <td>Requires .NET 4.0 or above
                    </td>
                    <td>Requires .NET 3.5 or above
                    </td>
                </tr>
            </tbody>
        </table>