# RF-27
En saseip se implementar la seguridad a nivel de menus y paginas en base a los Permisos por rol que tenga el usuario logeado.

Verifica que los menus y elementos de menu se habiliten solo si el usuario logeado con un rol tiene permiso de acceso a esas opciones

Verifica si las paginas *FluxView el el usuario logeado con un rol tiene permiso de acceso a esas opciones, y si teien permiso de acceso
verificar si tiene permiso para crear nuevo registro, guardar, editar eliminar (es decir si se debe o no mostrar los botones con estas
acciones).

Debes revisar que si un ususario se logea y no tiene permiso no vea las opciones del menu ni de los formularios.

Incluso si coloca la url directamente se debe validar, si esta logeado y dos si tiene permisos.



Anteriormente se usaba
@PageWidgetAllow(role = { jcf.AppRole.ADMIN, jcf.AppRole.MANAGER })
pero revisa si esto aplica con los nuevos cambios debido a que ahora se valida contra los perfiles de cada rol. Es decir no son valores fijos
en el codigo, si que se produccen por la indicacion del administrador desde la pagina /permisos esta información se debe almacenar en la base de datos-


ajusta esta validacion a las nuevas caracteristicas para que valide si el usuario puede o no tener acceso a la pagina y si tiene acceso a la pagina
los botones para Guardar, Editar, Eliminar , crear nuevo registro tambien se deben verificar.


public final class EmpresasSucursalesFluxView {
}


