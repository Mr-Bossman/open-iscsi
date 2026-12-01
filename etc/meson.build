# meson build file for etc

subdir('systemd')

# for our interface example file
iscsi_etc_iface_file_src = files('iface.example')


# # for our config file (NAME.template -> NAME)
iscsi_etc_config_file = ['iscsid.conf']
iscsi_etc_config_file_arr = {}
foreach t: iscsi_etc_config_file
  iscsi_etc_config_file_arr += {t: files(t + '.template')}
endforeach
